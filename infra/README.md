# AWS CLI Infrastructure Guide

Use this guide to create the lab infrastructure without Terraform.

Architecture pieces:

- MLflow runs on an EC2 instance at `http://EC2_PUBLIC_IP:5000`.
- GitHub Actions assumes an AWS IAM role through OpenID Connect.
- GitHub Actions starts the SageMaker pipeline.
- SageMaker trains the Hyderabad house price model, logs metrics to MLflow, saves `model.tar.gz` to S3, and registers the model.
- Lambda loads `model.tar.gz` from S3.
- API Gateway exposes Lambda at `/predict`.
- The frontend calls the API Gateway URL.

## Correct Run Sequence

Follow this order only:

1. Create S3 model bucket.
2. Create SageMaker execution role.
3. Create MLflow EC2 and confirm `http://PUBLIC_IP:5000` opens.
4. Create or update GitHub OIDC role.
5. Add GitHub secret `AWS_GITHUB_ACTIONS_ROLE_ARN`.
6. Add GitHub variables `SAGEMAKER_ROLE_ARN`, `MODEL_BUCKET`, and `MLFLOW_TRACKING_URI`.
7. Run GitHub Actions to start SageMaker training.
8. Check SageMaker training job, Model Registry, MLflow experiment, and S3 model artifact.
9. Copy latest S3 `model.tar.gz` key.
10. Create or update Lambda with `MODEL_BUCKET` and `MODEL_KEY`.
11. Create API Gateway route `POST /predict`.
12. Test API Gateway.
13. Connect frontend.

## 1. Set Variables

```bash
export AWS_REGION=ap-south-1
export PROJECT=sagemaker-mlops-lab
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export GITHUB_OWNER=YOUR_GITHUB_USER_OR_ORG
export GITHUB_REPO=YOUR_REPO_NAME
export MODEL_BUCKET=$PROJECT-models-$ACCOUNT_ID
export FRONTEND_BUCKET=$PROJECT-frontend-$ACCOUNT_ID
export KEY_PAIR_NAME=mlops-user
```

Console steps:

1. Open AWS Console.
2. In the top-right region selector, choose `Asia Pacific (Mumbai) ap-south-1`.
3. Keep this same region for S3, EC2, SageMaker, Lambda, and API Gateway during the lab.
4. Open your terminal and keep the CLI variables above for commands.

## 2. Create S3 Buckets

```bash
aws s3 mb s3://$MODEL_BUCKET --region $AWS_REGION
aws s3 mb s3://$FRONTEND_BUCKET --region $AWS_REGION
```

Console steps:

1. Search `S3`.
2. Go to `S3` -> `Buckets`.
3. Click `Create bucket`.
4. Bucket name: enter `sagemaker-mlops-lab-models-YOUR_ACCOUNT_ID`.
5. AWS Region: choose `Asia Pacific (Mumbai) ap-south-1`.
6. Keep `Block all public access` enabled for the model bucket.
7. Click `Create bucket`.
8. Repeat for `sagemaker-mlops-lab-frontend-YOUR_ACCOUNT_ID`.
9. For the frontend bucket only, you can later disable block public access if you want S3 static website hosting.

## 3. Create SageMaker Execution Role

```bash
cat > sagemaker-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "sagemaker.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role \
  --role-name $PROJECT-sagemaker-exec \
  --assume-role-policy-document file://sagemaker-trust.json

aws iam attach-role-policy \
  --role-name $PROJECT-sagemaker-exec \
  --policy-arn arn:aws:iam::aws:policy/AmazonSageMakerFullAccess

export SAGEMAKER_ROLE_ARN=$(aws iam get-role \
  --role-name $PROJECT-sagemaker-exec \
  --query Role.Arn \
  --output text)
```

Console steps for the same SageMaker role:

1. Open AWS Console.
2. Search `IAM`.
3. Go to `IAM` -> `Roles`.
4. Click `Create role`.
5. Trusted entity type: choose `AWS service`.
6. Service or use case: choose `SageMaker`.
7. Use case: choose `SageMaker - Execution`.
8. Click `Next`.
9. Permission policy: search and select `AmazonSageMakerFullAccess`.
10. Click `Next`.
11. Role name: enter `sagemaker-mlops-lab-sagemaker-exec`.
12. Click `Create role`.
13. Open the created role and copy the `ARN`.
14. Use that ARN as GitHub variable `SAGEMAKER_ROLE_ARN`.

## 4. Create MLflow EC2 Server

This is the MLflow box in the diagram.

```bash
export AWS_REGION=ap-south-1
export PROJECT=sagemaker-mlops-lab
export KEY_PAIR_NAME=mlops-user
export MY_IP=$(curl -s https://checkip.amazonaws.com)/32

export VPC_ID=$(aws ec2 describe-vpcs \
  --region $AWS_REGION \
  --filters Name=isDefault,Values=true \
  --query "Vpcs[0].VpcId" \
  --output text)

export SUBNET_ID=$(aws ec2 describe-subnets \
  --region $AWS_REGION \
  --filters Name=vpc-id,Values=$VPC_ID \
  --query "Subnets[0].SubnetId" \
  --output text)

export SG_ID=$(aws ec2 describe-security-groups \
  --region $AWS_REGION \
  --filters Name=group-name,Values=$PROJECT-mlflow-sg Name=vpc-id,Values=$VPC_ID \
  --query "SecurityGroups[0].GroupId" \
  --output text)

if [ "$SG_ID" = "None" ] || [ -z "$SG_ID" ]; then
  export SG_ID=$(aws ec2 create-security-group \
    --region $AWS_REGION \
    --group-name $PROJECT-mlflow-sg \
    --description "MLflow tracking server" \
    --vpc-id $VPC_ID \
    --query GroupId \
    --output text)
fi

aws ec2 authorize-security-group-ingress --region $AWS_REGION --group-id $SG_ID --protocol tcp --port 22 --cidr $MY_IP || true
aws ec2 authorize-security-group-ingress --region $AWS_REGION --group-id $SG_ID --protocol tcp --port 5000 --cidr $MY_IP || true

cat > mlflow-user-data.sh <<'EOF'
#!/bin/bash
yum update -y
yum install -y python3-pip
python3 -m venv /opt/mlflow-venv
/opt/mlflow-venv/bin/pip install --upgrade pip
/opt/mlflow-venv/bin/pip install mlflow boto3
mkdir -p /opt/mlflow
nohup /opt/mlflow-venv/bin/mlflow server \
  --host 0.0.0.0 \
  --port 5000 \
  --backend-store-uri sqlite:////opt/mlflow/mlflow.db \
  --default-artifact-root /opt/mlflow/artifacts \
  > /var/log/mlflow.log 2>&1 &
EOF

export AMI_ID=$(aws ec2 describe-images \
  --region $AWS_REGION \
  --owners amazon \
  --filters "Name=name,Values=al2023-ami-2023.*-kernel-*-x86_64" "Name=state,Values=available" \
  --query "sort_by(Images, &CreationDate)[-1].ImageId" \
  --output text)

if [ "$AMI_ID" = "None" ] || [ -z "$AMI_ID" ]; then
  echo "No Amazon Linux 2023 AMI found in $AWS_REGION"
  exit 1
fi

export MLFLOW_INSTANCE_ID=$(aws ec2 run-instances \
  --region $AWS_REGION \
  --image-id $AMI_ID \
  --instance-type t3.micro \
  --key-name $KEY_PAIR_NAME \
  --subnet-id $SUBNET_ID \
  --security-group-ids $SG_ID \
  --user-data file://mlflow-user-data.sh \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=$PROJECT-mlflow}]" \
  --query "Instances[0].InstanceId" \
  --output text)

aws ec2 wait instance-running --region $AWS_REGION --instance-ids $MLFLOW_INSTANCE_ID

export MLFLOW_PUBLIC_IP=$(aws ec2 describe-instances \
  --region $AWS_REGION \
  --instance-ids $MLFLOW_INSTANCE_ID \
  --query "Reservations[0].Instances[0].PublicIpAddress" \
  --output text)

export MLFLOW_TRACKING_URI=http://$MLFLOW_PUBLIC_IP:5000
echo $MLFLOW_TRACKING_URI
```

Windows PowerShell version:

```powershell
$env:AWS_REGION = "ap-south-1"
$env:PROJECT = "sagemaker-mlops-lab"
$env:KEY_PAIR_NAME = "mlops-user"
$env:ACCOUNT_ID = aws sts get-caller-identity --query Account --output text
$env:MODEL_BUCKET = "$env:PROJECT-models-$env:ACCOUNT_ID"
$env:FRONTEND_BUCKET = "$env:PROJECT-frontend-$env:ACCOUNT_ID"
$MY_IP = "$(Invoke-RestMethod https://checkip.amazonaws.com)/32"

$VPC_ID = aws ec2 describe-vpcs `
  --region $env:AWS_REGION `
  --filters Name=isDefault,Values=true `
  --query "Vpcs[0].VpcId" `
  --output text

$SUBNET_ID = aws ec2 describe-subnets `
  --region $env:AWS_REGION `
  --filters Name=vpc-id,Values=$VPC_ID `
  --query "Subnets[0].SubnetId" `
  --output text

$SG_ID = aws ec2 create-security-group `
  --region $env:AWS_REGION `
  --group-name "$env:PROJECT-mlflow-sg" `
  --description "MLflow tracking server" `
  --vpc-id $VPC_ID `
  --query GroupId `
  --output text

aws ec2 authorize-security-group-ingress --region $env:AWS_REGION --group-id $SG_ID --protocol tcp --port 22 --cidr $MY_IP
aws ec2 authorize-security-group-ingress --region $env:AWS_REGION --group-id $SG_ID --protocol tcp --port 5000 --cidr $MY_IP

@'
#!/bin/bash
yum update -y
yum install -y python3-pip
python3 -m venv /opt/mlflow-venv
/opt/mlflow-venv/bin/pip install --upgrade pip
/opt/mlflow-venv/bin/pip install mlflow boto3
mkdir -p /opt/mlflow
nohup /opt/mlflow-venv/bin/mlflow server --host 0.0.0.0 --port 5000 --backend-store-uri sqlite:////opt/mlflow/mlflow.db --default-artifact-root /opt/mlflow/artifacts > /var/log/mlflow.log 2>&1 &
'@ | Set-Content -Path mlflow-user-data.sh -Encoding ascii

$AMI_ID = aws ec2 describe-images `
  --region $env:AWS_REGION `
  --owners amazon `
  --filters "Name=name,Values=al2023-ami-2023.*-kernel-*-x86_64" "Name=state,Values=available" `
  --query "sort_by(Images, &CreationDate)[-1].ImageId" `
  --output text

if ($AMI_ID -eq "None" -or [string]::IsNullOrWhiteSpace($AMI_ID)) {
  throw "No Amazon Linux 2023 AMI found in $env:AWS_REGION"
}

$MLFLOW_INSTANCE_ID = aws ec2 run-instances `
  --region $env:AWS_REGION `
  --image-id $AMI_ID `
  --instance-type t3.micro `
  --key-name $env:KEY_PAIR_NAME `
  --subnet-id $SUBNET_ID `
  --security-group-ids $SG_ID `
  --user-data file://mlflow-user-data.sh `
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=$env:PROJECT-mlflow}]" `
  --query "Instances[0].InstanceId" `
  --output text

aws ec2 wait instance-running --region $env:AWS_REGION --instance-ids $MLFLOW_INSTANCE_ID

$MLFLOW_PUBLIC_IP = aws ec2 describe-instances `
  --region $env:AWS_REGION `
  --instance-ids $MLFLOW_INSTANCE_ID `
  --query "Reservations[0].Instances[0].PublicIpAddress" `
  --output text

$env:MLFLOW_TRACKING_URI = "http://$MLFLOW_PUBLIC_IP`:5000"
$env:MLFLOW_TRACKING_URI
```

Console steps:

1. Search `EC2`.
2. Go to `EC2` -> `Security Groups`.
3. Click `Create security group`.
4. Security group name: enter `sagemaker-mlops-lab-mlflow-sg`.
5. Description: enter `MLflow tracking server`.
6. VPC: choose the `default` VPC.
7. Inbound rules:
   - Add rule: `Custom TCP`, port `5000`, source `My IP`.
   - Optional SSH rule: `SSH`, port `22`, source `My IP`.
8. Click `Create security group`.
9. Go to `EC2` -> `Instances`.
10. Click `Launch instances`.
11. Name: enter `sagemaker-mlops-lab-mlflow`.
12. AMI: choose `Amazon Linux 2023`.
13. Instance type: choose `t3.micro`.
14. Key pair: choose existing key pair `mlops-user`.
15. Network settings: choose the `default` VPC and a public subnet.
16. Security group: select `sagemaker-mlops-lab-mlflow-sg`.
17. Advanced details -> User data: paste the script from `mlflow-user-data.sh`.
18. Click `Launch instance`.
19. Wait until instance state is `Running`.
20. Copy the `Public IPv4 address`.
21. Open `http://PUBLIC_IP:5000` in the browser.
22. Use `http://PUBLIC_IP:5000` as GitHub variable `MLFLOW_TRACKING_URI`.

## 5. Create GitHub Actions OIDC Role

```bash
export GITHUB_REPO=end-to-end-sagemaker-mlops-pipeline-v2
export GITHUB_OIDC_PROVIDER_ARN=arn:aws:iam::$ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com

aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1 || true

cat > github-actions-trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "$GITHUB_OIDC_PROVIDER_ARN"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
      },
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:$GITHUB_OWNER/$GITHUB_REPO:*"
      }
    }
  }]
}
EOF

if aws iam get-role --role-name $PROJECT-github-actions >/dev/null 2>&1; then
  aws iam update-assume-role-policy \
    --role-name $PROJECT-github-actions \
    --policy-document file://github-actions-trust.json
else
  aws iam create-role \
    --role-name $PROJECT-github-actions \
    --assume-role-policy-document file://github-actions-trust.json
fi

cat > github-actions-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "sagemaker:*",
      "iam:PassRole",
      "s3:*",
      "logs:*",
      "cloudwatch:*"
    ],
    "Resource": "*"
  }]
}
EOF

aws iam put-role-policy \
  --role-name $PROJECT-github-actions \
  --policy-name $PROJECT-github-actions-policy \
  --policy-document file://github-actions-policy.json

export AWS_GITHUB_ACTIONS_ROLE_ARN=$(aws iam get-role \
  --role-name $PROJECT-github-actions \
  --query Role.Arn \
  --output text)

echo $AWS_GITHUB_ACTIONS_ROLE_ARN
```

GitHub repo settings:

- Secret: `AWS_GITHUB_ACTIONS_ROLE_ARN`
- Variable: `SAGEMAKER_ROLE_ARN`
- Variable: `MODEL_BUCKET`
- Variable: `MLFLOW_TRACKING_URI`

Print values to add in GitHub:

```bash
echo "AWS_GITHUB_ACTIONS_ROLE_ARN=$AWS_GITHUB_ACTIONS_ROLE_ARN"
echo "SAGEMAKER_ROLE_ARN=$SAGEMAKER_ROLE_ARN"
echo "MODEL_BUCKET=$MODEL_BUCKET"
echo "MLFLOW_TRACKING_URI=$MLFLOW_TRACKING_URI"
```

Add them using GitHub CLI:

```bash
export GITHUB_OWNER=YOUR_GITHUB_USERNAME_OR_ORG
export GITHUB_REPO=end-to-end-sagemaker-mlops-pipeline-v2

gh secret set AWS_GITHUB_ACTIONS_ROLE_ARN \
  --repo $GITHUB_OWNER/$GITHUB_REPO \
  --body "$AWS_GITHUB_ACTIONS_ROLE_ARN"

gh variable set SAGEMAKER_ROLE_ARN \
  --repo $GITHUB_OWNER/$GITHUB_REPO \
  --body "$SAGEMAKER_ROLE_ARN"

gh variable set MODEL_BUCKET \
  --repo $GITHUB_OWNER/$GITHUB_REPO \
  --body "$MODEL_BUCKET"

gh variable set MLFLOW_TRACKING_URI \
  --repo $GITHUB_OWNER/$GITHUB_REPO \
  --body "$MLFLOW_TRACKING_URI"
```

AWS Console steps for OIDC:

1. Search `IAM`.
2. Go to `IAM` -> `Identity providers`.
3. Click `Add provider`.
4. Provider type: choose `OpenID Connect`.
5. Provider URL: enter `https://token.actions.githubusercontent.com`.
6. Audience: enter `sts.amazonaws.com`.
7. Click `Add provider`.
8. Go to `IAM` -> `Roles`.
9. Click `Create role`.
10. Trusted entity type: choose `Web identity`.
11. Identity provider: choose `token.actions.githubusercontent.com`.
12. Audience: choose `sts.amazonaws.com`.
13. GitHub organization: enter your GitHub owner if the console asks.
14. Click `Next`.
15. Attach permission policies, or skip and add an inline policy after creating the role.
16. Role name: enter `sagemaker-mlops-lab-github-actions`.
17. Click `Create role`.
18. Open the role -> `Trust relationships` -> `Edit trust policy`.
19. Add the repo condition so only your repo can assume it:

```json
"StringLike": {
  "token.actions.githubusercontent.com:sub": "repo:YOUR_GITHUB_OWNER/YOUR_GITHUB_REPO:*"
}
```

20. Open the role -> `Permissions` -> `Add permissions` -> `Create inline policy`.
21. Choose `JSON`.
22. Paste the `github-actions-policy.json` from the CLI section.
23. Name the policy `sagemaker-mlops-lab-github-actions-policy`.
24. Save the policy.
25. Copy the role ARN.

GitHub Console steps:

1. Open your GitHub repository.
2. Go to `Settings` -> `Secrets and variables` -> `Actions`.
3. Click `New repository secret`.
4. Name: `AWS_GITHUB_ACTIONS_ROLE_ARN`.
5. Value: paste the IAM role ARN.
6. Go to `Variables`.
7. Add `SAGEMAKER_ROLE_ARN`, `MODEL_BUCKET`, and `MLFLOW_TRACKING_URI`.

## 6. Create Lambda Role

```bash
cat > lambda-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role \
  --role-name $PROJECT-lambda \
  --assume-role-policy-document file://lambda-trust.json

aws iam attach-role-policy \
  --role-name $PROJECT-lambda \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

cat > lambda-s3-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::$MODEL_BUCKET/*"
  }]
}
EOF

aws iam put-role-policy \
  --role-name $PROJECT-lambda \
  --policy-name $PROJECT-lambda-s3-read \
  --policy-document file://lambda-s3-policy.json

export LAMBDA_ROLE_ARN=$(aws iam get-role \
  --role-name $PROJECT-lambda \
  --query Role.Arn \
  --output text)
```

Console steps:

1. Search `IAM`.
2. Go to `IAM` -> `Roles`.
3. Click `Create role`.
4. Trusted entity type: choose `AWS service`.
5. Service or use case: choose `Lambda`.
6. Click `Next`.
7. Permission policy: search and select `AWSLambdaBasicExecutionRole`.
8. Click `Next`.
9. Role name: enter `sagemaker-mlops-lab-lambda`.
10. Click `Create role`.
11. Open the created role.
12. Go to `Permissions` -> `Add permissions` -> `Create inline policy`.
13. Choose `JSON`.
14. Paste the S3 read policy from `lambda-s3-policy.json`.
15. Name the policy `sagemaker-mlops-lab-lambda-s3-read`.
16. Save the policy.
17. Copy the role ARN as `LAMBDA_ROLE_ARN`.

## 7. Create Lambda Function

Run from the repo root.

```bash
python -c "import zipfile; zipfile.ZipFile('lambda.zip','w').write('lambda/inference_app.py','inference_app.py')"

aws lambda create-function \
  --function-name $PROJECT-inference \
  --runtime python3.11 \
  --role $LAMBDA_ROLE_ARN \
  --handler inference_app.handler \
  --zip-file fileb://lambda.zip \
  --timeout 30 \
  --environment "Variables={MODEL_BUCKET=$MODEL_BUCKET,MODEL_KEY=artifacts/replace-after-training/model.tar.gz}"
```

Console steps:

1. Run the Python zip command from the repo root to create `lambda.zip`.
2. Search `Lambda`.
3. Go to `Lambda` -> `Functions`.
4. Click `Create function`.
5. Choose `Author from scratch`.
6. Function name: enter `sagemaker-mlops-lab-inference`.
7. Runtime: choose `Python 3.11`.
8. Architecture: choose `x86_64`.
9. Permissions: choose `Use an existing role`.
10. Existing role: select `sagemaker-mlops-lab-lambda`.
11. Click `Create function`.
12. In the function page, go to `Code`.
13. Click `Upload from` -> `.zip file`.
14. Upload `lambda.zip`.
15. Click `Save`.
16. Go to `Configuration` -> `Environment variables`.
17. Add `MODEL_BUCKET` with your model bucket name.
18. Add `MODEL_KEY` with a placeholder first, then replace it after training with the real `model.tar.gz` key.
19. Go to `Configuration` -> `General configuration`.
20. Set timeout to `30 seconds`.

After training, update `MODEL_KEY` to the real `model.tar.gz` key from S3:

For this completed lab run, the model artifact is:

```text
s3://sagemaker-mlops-lab-models-559352513391/artifacts/pipelines-qvytpjni9df7-TrainHyderabadHouseP-kMMtoaGI99/output/model.tar.gz
```

```bash
export MODEL_BUCKET=sagemaker-mlops-lab-models-559352513391
export MODEL_KEY=artifacts/pipelines-qvytpjni9df7-TrainHyderabadHouseP-kMMtoaGI99/output/model.tar.gz

aws lambda update-function-configuration \
  --region ap-south-1 \
  --function-name $PROJECT-inference \
  --environment "Variables={MODEL_BUCKET=$MODEL_BUCKET,MODEL_KEY=$MODEL_KEY}"
```

## 8. Create API Gateway

```bash
export API_ID=$(aws apigatewayv2 create-api \
  --name $PROJECT-api \
  --protocol-type HTTP \
  --cors-configuration AllowOrigins="*",AllowMethods="POST,OPTIONS",AllowHeaders="content-type" \
  --query ApiId \
  --output text)

export LAMBDA_ARN=$(aws lambda get-function \
  --function-name $PROJECT-inference \
  --query Configuration.FunctionArn \
  --output text)

export INTEGRATION_ID=$(aws apigatewayv2 create-integration \
  --api-id $API_ID \
  --integration-type AWS_PROXY \
  --integration-uri $LAMBDA_ARN \
  --payload-format-version 2.0 \
  --query IntegrationId \
  --output text)

aws apigatewayv2 create-route \
  --api-id $API_ID \
  --route-key "POST /predict" \
  --target integrations/$INTEGRATION_ID

aws apigatewayv2 create-stage \
  --api-id $API_ID \
  --stage-name '$default' \
  --auto-deploy

aws lambda add-permission \
  --function-name $PROJECT-inference \
  --statement-id AllowApiGatewayInvoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$AWS_REGION:$ACCOUNT_ID:$API_ID/*/*"

export API_URL=$(aws apigatewayv2 get-api \
  --api-id $API_ID \
  --query ApiEndpoint \
  --output text)
echo $API_URL
```

Console steps:

1. Search `API Gateway`.
2. Go to `API Gateway` -> `APIs`.
3. Click `Create API`.
4. Under `HTTP API`, click `Build`.
5. Integrations: choose `Lambda`.
6. Lambda function: select `sagemaker-mlops-lab-inference`.
7. API name: enter `sagemaker-mlops-lab-api`.
8. Click `Next`.
9. Configure route:
   - Method: `POST`.
   - Resource path: `/predict`.
10. Click `Next`.
11. Stage: keep `$default`.
12. Enable auto-deploy.
13. Click `Create`.
14. Open the API and copy the `Invoke URL`.
15. Use that URL as `API_URL`.

## 9. Run Training From GitHub Actions

Push to `main`, or run the workflow manually.

Console path:

1. GitHub repo -> Actions.
2. Open `SageMaker MLOps Lab`.
3. Click `Run workflow`.
4. Watch the `run-pipeline` job.

AWS Console checks:

1. SageMaker -> Pipelines -> `sagemaker-mlops-lab`.
2. SageMaker -> Training jobs -> latest job.
3. SageMaker -> Model registry -> `sagemaker-mlops-lab-models`.
4. EC2 -> open MLflow URL -> Experiments -> `hyderabad-house-price-lab`.
5. S3 -> model bucket -> copy the latest `model.tar.gz` key.

## 10. Test Lambda And API Gateway

```bash
export API_URL=https://zxbyhhvixj.execute-api.ap-south-1.amazonaws.com

curl -X POST "$API_URL/predict" \
  -H "content-type: application/json" \
  -d '{"features":[1200,3,2,5,8]}'
```

Expected response includes:

```json
{
  "problem": "Hyderabad house price prediction",
  "estimated_price_lakhs": 40.55,
  "estimated_price_inr": 4054907.26
}
```

## 11. Frontend Demo

Run the frontend from localhost:

```bash
cd frontend
python -m http.server 8000
```

Open:

```text
http://localhost:8000
```

Do not open `index.html` directly from disk because browser origin becomes `null` and API Gateway CORS can block it.

Console alternative:

1. Search `S3`.
2. Go to `S3` -> `Buckets`.
3. Open the frontend bucket.
4. Upload `frontend/index.html`.
5. Go to `Properties`.
6. Scroll to `Static website hosting`.
7. Click `Edit`.
8. Choose `Enable`.
9. Hosting type: choose `Host a static website`.
10. Index document: enter `index.html`.
11. Save changes.
12. Go to `Permissions`.
13. If you want a public demo page, disable block public access for this frontend bucket only.
14. Add a bucket policy that allows public `s3:GetObject` for `arn:aws:s3:::FRONTEND_BUCKET/*`.
15. Copy the static website endpoint from `Properties`.

## 12. Cleanup

One-command cleanup from Bash:

```bash
bash scripts/delete_lab.sh
```

To also delete the account-level GitHub OIDC provider, run:

```bash
DELETE_GITHUB_OIDC_PROVIDER=true bash scripts/delete_lab.sh
```

Keep `DELETE_GITHUB_OIDC_PROVIDER=false` if the same AWS account uses GitHub Actions OIDC for other repos.

```bash
aws lambda delete-function --function-name $PROJECT-inference
aws apigatewayv2 delete-api --api-id $API_ID
aws ec2 terminate-instances --instance-ids $MLFLOW_INSTANCE_ID
aws s3 rm s3://$MODEL_BUCKET --recursive
aws s3 rb s3://$MODEL_BUCKET
aws s3 rm s3://$FRONTEND_BUCKET --recursive
aws s3 rb s3://$FRONTEND_BUCKET
```

Console cleanup:

1. SageMaker -> Pipelines -> delete `sagemaker-mlops-lab`.
2. SageMaker -> Training jobs -> confirm no jobs are running.
3. SageMaker -> Model registry -> delete old model packages and package group.
4. Lambda -> Functions -> delete `sagemaker-mlops-lab-inference`.
5. API Gateway -> APIs -> delete `sagemaker-mlops-lab-api`.
6. EC2 -> Instances -> terminate `sagemaker-mlops-lab-mlflow`.
7. EC2 -> Security Groups -> delete `sagemaker-mlops-lab-mlflow-sg`.
8. S3 -> Buckets -> empty and delete model and frontend buckets.
9. IAM -> Roles -> delete `sagemaker-mlops-lab-sagemaker-exec`, `sagemaker-mlops-lab-github-actions`, and `sagemaker-mlops-lab-lambda`.
10. IAM -> Identity providers -> delete `token.actions.githubusercontent.com` if it is only used for this lab.
