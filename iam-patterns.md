# IAM Permission Patterns for Cloudblocks Operations

Required IAM actions per service operation. "Minimum required" means the operation
will fail with AccessDenied without these. Additional actions may be needed for
tagging, logging, or cross-service integrations.

---

## EC2

| Operation | Required IAM Actions |
|---|---|
| List instances (scan) | `ec2:DescribeInstances` |
| List VPCs (scan) | `ec2:DescribeVpcs` |
| List subnets (scan) | `ec2:DescribeSubnets` |
| List security groups (scan) | `ec2:DescribeSecurityGroups` |
| List key pairs (scan) | `ec2:DescribeKeyPairs` |
| Create instance | `ec2:RunInstances`, `ec2:CreateTags`, `ec2:DescribeImages` |
| Create instance with instance profile | + `iam:PassRole` |
| Create VPC | `ec2:CreateVpc`, `ec2:CreateTags` |
| Create subnet | `ec2:CreateSubnet`, `ec2:CreateTags` |
| Create security group | `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:CreateTags` |
| Delete instance | `ec2:TerminateInstances` |
| Delete VPC | `ec2:DeleteVpc` |
| Delete subnet | `ec2:DeleteSubnet` |
| Delete security group | `ec2:DeleteSecurityGroup` |
| Start/stop instance | `ec2:StartInstances`, `ec2:StopInstances` |
| Create IGW | `ec2:CreateInternetGateway`, `ec2:AttachInternetGateway`, `ec2:CreateTags` |
| Create NAT Gateway | `ec2:CreateNatGateway`, `ec2:AllocateAddress`, `ec2:CreateTags` |

---

## RDS

| Operation | Required IAM Actions |
|---|---|
| List DB instances (scan) | `rds:DescribeDBInstances` |
| Create DB instance | `rds:CreateDBInstance`, `rds:AddTagsToResource` |
| Create DB instance in VPC | + `ec2:DescribeVpcs`, `ec2:DescribeSubnets`, `ec2:DescribeSecurityGroups` |
| Delete DB instance | `rds:DeleteDBInstance` |
| Modify DB instance | `rds:ModifyDBInstance` |

---

## S3

| Operation | Required IAM Actions |
|---|---|
| List buckets (scan) | `s3:ListAllMyBuckets` |
| Create bucket | `s3:CreateBucket` |
| Create bucket (block public access) | + `s3:PutBucketPublicAccessBlock` |
| Delete bucket | `s3:DeleteBucket` |
| Delete bucket (force, with objects) | + `s3:DeleteObject`, `s3:ListBucketVersions`, `s3:DeleteObjectVersion` |

---

## Lambda

| Operation | Required IAM Actions |
|---|---|
| List functions (scan) | `lambda:ListFunctions` |
| Create function | `lambda:CreateFunction`, `iam:PassRole` |
| Create function in VPC | + `ec2:DescribeVpcs`, `ec2:DescribeSubnets`, `ec2:DescribeSecurityGroups`, `ec2:CreateNetworkInterface` |
| Delete function | `lambda:DeleteFunction` |
| Update function code | `lambda:UpdateFunctionCode` |
| Update function config | `lambda:UpdateFunctionConfiguration` |

---

## ALB / ELBv2

| Operation | Required IAM Actions |
|---|---|
| List load balancers (scan) | `elasticloadbalancing:DescribeLoadBalancers` |
| Create load balancer | `elasticloadbalancing:CreateLoadBalancer`, `ec2:DescribeSubnets`, `ec2:DescribeSecurityGroups` |
| Delete load balancer | `elasticloadbalancing:DeleteLoadBalancer` |

---

## CloudFront

| Operation | Required IAM Actions |
|---|---|
| List distributions (scan) | `cloudfront:ListDistributions` |
| Create distribution | `cloudfront:CreateDistribution` |
| Update distribution | `cloudfront:GetDistributionConfig`, `cloudfront:UpdateDistribution` |
| Delete distribution | `cloudfront:GetDistributionConfig`, `cloudfront:UpdateDistribution`, `cloudfront:DeleteDistribution` |
| Create invalidation | `cloudfront:CreateInvalidation` |
| Attach ACM cert to CF | + `acm:ListCertificates`, `acm:DescribeCertificate` |

---

## API Gateway v2

| Operation | Required IAM Actions |
|---|---|
| List APIs (scan) | `apigateway:GET` on `arn:aws:apigateway:*::/apis` |
| List routes (scan) | `apigateway:GET` on `arn:aws:apigateway:*::/apis/*/routes` |
| Create API | `apigateway:POST` on `arn:aws:apigateway:*::/apis` |
| Create route | `apigateway:POST` on `arn:aws:apigateway:*::/apis/*/routes` |
| Delete API | `apigateway:DELETE` on `arn:aws:apigateway:*::/apis/*` |

---

## SNS

| Operation | Required IAM Actions |
|---|---|
| List topics (scan) | `sns:ListTopics` |
| List subscriptions (scan) | `sns:ListSubscriptionsByTopic` |
| Create topic | `sns:CreateTopic` |
| Delete topic | `sns:DeleteTopic` |
| Subscribe (Lambda) | `sns:Subscribe`, `lambda:AddPermission` |

---

## SQS

| Operation | Required IAM Actions |
|---|---|
| List queues (scan) | `sqs:ListQueues` |
| Create queue | `sqs:CreateQueue` |
| Delete queue | `sqs:DeleteQueue` |

---

## DynamoDB

| Operation | Required IAM Actions |
|---|---|
| List tables (scan) | `dynamodb:ListTables` |
| Create table | `dynamodb:CreateTable` |
| Delete table | `dynamodb:DeleteTable` |

---

## Secrets Manager

| Operation | Required IAM Actions |
|---|---|
| List secrets (scan) | `secretsmanager:ListSecrets` |
| Get secret value | `secretsmanager:GetSecretValue` |
| Create secret | `secretsmanager:CreateSecret` |
| Delete secret | `secretsmanager:DeleteSecret` |

---

## ACM

| Operation | Required IAM Actions |
|---|---|
| List certificates (scan) | `acm:ListCertificates`, `acm:DescribeCertificate` |
| Request certificate | `acm:RequestCertificate` |
| Delete certificate | `acm:DeleteCertificate` |

---

## ECR

| Operation | Required IAM Actions |
|---|---|
| List repositories (scan) | `ecr:DescribeRepositories` |
| Create repository | `ecr:CreateRepository` |
| Delete repository | `ecr:DeleteRepository` |
| Push image | `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:PutImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload` |

---

## SSM Parameter Store

| Operation | Required IAM Actions |
|---|---|
| List parameters (scan) | `ssm:DescribeParameters` |
| Get parameter value | `ssm:GetParameter`, `ssm:GetParameters` |
| Create parameter | `ssm:PutParameter` |
| Delete parameter | `ssm:DeleteParameter` |

---

## Route 53

| Operation | Required IAM Actions |
|---|---|
| List hosted zones (scan) | `route53:ListHostedZones` |
| Create hosted zone | `route53:CreateHostedZone` |
| Delete hosted zone | `route53:DeleteHostedZone` |
| Manage records | `route53:ChangeResourceRecordSets` |

---

## Step Functions

| Operation | Required IAM Actions |
|---|---|
| List state machines (scan) | `states:ListStateMachines` |
| Create state machine | `states:CreateStateMachine`, `iam:PassRole` |
| Delete state machine | `states:DeleteStateMachine` |
| Start execution | `states:StartExecution` |

---

## EventBridge

| Operation | Required IAM Actions |
|---|---|
| List event buses (scan) | `events:ListEventBuses` |
| Create event bus | `events:CreateEventBus` |
| Delete event bus | `events:DeleteEventBus` |
| Put rule | `events:PutRule`, `events:PutTargets` |

---

## Minimum Cloudblocks Read-Only Scan Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "ec2:DescribeInstances", "ec2:DescribeVpcs", "ec2:DescribeSubnets",
      "ec2:DescribeSecurityGroups", "ec2:DescribeKeyPairs",
      "ec2:DescribeInternetGateways", "ec2:DescribeNatGateways",
      "rds:DescribeDBInstances",
      "s3:ListAllMyBuckets",
      "lambda:ListFunctions",
      "elasticloadbalancing:DescribeLoadBalancers",
      "cloudfront:ListDistributions",
      "apigateway:GET",
      "sns:ListTopics", "sns:ListSubscriptionsByTopic",
      "sqs:ListQueues",
      "dynamodb:ListTables",
      "secretsmanager:ListSecrets",
      "acm:ListCertificates", "acm:DescribeCertificate",
      "ecr:DescribeRepositories",
      "ssm:DescribeParameters",
      "route53:ListHostedZones",
      "states:ListStateMachines",
      "events:ListEventBuses"
    ],
    "Resource": "*"
  }]
}
```
