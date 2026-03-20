---
name: aws-docs-lookup
description: >
  Proactively look up authoritative AWS and LocalStack documentation. Activate
  automatically — without being asked — when ANY of these appear in the conversation:
  (1) AWS error code strings (InvalidClientTokenId, AccessDenied, ThrottlingException,
  DBSubnetGroupNotFoundFault, InvalidAMIID.NotFound, NoSuchBucket, etc.),
  (2) LocalStack coverage questions ("does LocalStack support", "LocalStack Community",
  "LocalStack Pro", "works with LocalStack"),
  (3) IAM or permission questions ("what permissions", "IAM role for", "requires access to"),
  (4) Quota or limit questions ("service limit", "quota", "throttling", "max X per"),
  (5) SDK vs CLI questions ("SDK vs CLI", "CLI flag for", "API reference for"),
  (6) Any Cloudblocks service name (ec2, rds, s3, lambda, vpc, subnet, security-group,
  alb, igw, acm, cloudfront, apigw, sqs, sns, dynamodb, secretsmanager, ecr, ssm,
  nat-gateway, route53, stepfunctions, eventbridge) paired with uncertainty words
  (error, fails, doesn't work, required, supported, invalid, missing).
  During team meetings, validate claims before the team commits. During implementation,
  resolve errors and unknown behaviors against authoritative sources.
---

# AWS & LocalStack Docs Lookup

Proactive reference layer for AWS service knowledge. Three tiers: embedded instant answers,
deterministic doc fetches, search fallback.

## Activation

This skill activates WITHOUT being asked whenever the trigger patterns above appear.
Do not wait for explicit invocation. Surface the lookup result inline.

## Execution: Three-Tier Lookup

### Tier 1 — Read sub-files first (no network, instant)

Select sub-files based on what triggered:

| Trigger type | Sub-file to read |
|---|---|
| Error code string | Read `error-codes.md` (same directory as this file) |
| LocalStack coverage / service support | Read `localstack-coverage.md` (same directory — local only, may not exist) |
| IAM / permissions | Read `iam-patterns.md` (same directory as this file) |
| CLI syntax / SDK question | Skip to Tier 2 directly |

Multiple triggers → read multiple sub-files.
If `localstack-coverage.md` does not exist, skip it and go to Tier 2 for LocalStack questions.
If Tier 1 fully answers the question, **stop here**.

### Tier 2 — Deterministic WebFetch

Construct a canonical URL using the patterns and namespace table below, then fetch with WebFetch.

**URL patterns:**

| Source | Pattern |
|---|---|
| AWS CLI reference | `https://awscli.amazonaws.com/v2/documentation/api/latest/reference/{cli-service}/{command}.html` |
| AWS API reference | `https://docs.aws.amazon.com/{doc-namespace}/latest/APIReference/API_{Operation}.html` |
| AWS developer guide | `https://docs.aws.amazon.com/{doc-namespace}/latest/userguide/` |
| LocalStack coverage | `https://docs.localstack.cloud/references/coverage/coverage_{cli-service}/` |
| LocalStack user guide | `https://docs.localstack.cloud/user-guide/aws/{cli-service}/` |

**Namespace mapping:**

| Service / NodeType | doc-namespace | cli-service |
|---|---|---|
| ec2, vpc, subnet, security-group, igw, nat-gateway | `AWSEC2` | `ec2` |
| rds | `AmazonRDS` | `rds` |
| s3 | `AmazonS3` | `s3api` |
| lambda | `Lambda` | `lambda` |
| cloudfront | `AmazonCloudFront` | `cloudfront` |
| apigw, apigw-route | `apigatewayv2` | `apigatewayv2` |
| sns | `SNS` | `sns` |
| sqs | `SQS` | `sqs` |
| dynamo | `AmazonDynamoDB` | `dynamodb` |
| secret | `SecretsManager` | `secretsmanager` |
| acm | `acm` | `acm` |
| alb | `elasticloadbalancing` | `elbv2` |
| ssm-param | `systems-manager` | `ssm` |
| r53-zone | `Route53` | `route53` |
| sfn | `step-functions` | `stepfunctions` |
| eventbridge-bus | `EventBridge` | `events` |
| ecr-repo | `AmazonECR` | `ecr` |

If WebFetch returns a 404 or empty/irrelevant content, proceed to Tier 3.

### Tier 3 — WebSearch fallback

```
site:docs.aws.amazon.com {service} {topic}
site:docs.localstack.cloud {service}
```

Use for changelog entries, new feature docs, or anything outside standard URL patterns.

## Local-Only File Note

`localstack-coverage.md` is not distributed with this skill. To use LocalStack coverage
lookups offline, create it manually in `~/.claude/skills/aws-docs-lookup/localstack-coverage.md`
with your LocalStack Community/Pro service matrix. If absent, Tier 2 fetches
`docs.localstack.cloud/references/coverage/coverage_{service}/` instead.
