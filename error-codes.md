# AWS Error Code Reference

Quick-reference for the most common AWS errors in Cloudblocks operations.
Format: **Code** — meaning | most likely cause | fix pattern.

---

## Credential & Auth Errors

**InvalidClientTokenId**
Meaning: The AWS Access Key ID does not exist or is malformed.
Cause in Cloudblocks: Running a CLI command against real AWS with `AWS_ACCESS_KEY_ID=test`
(LocalStack dummy creds leaked to real endpoint). Happens when LocalStack Community doesn't
support the service (e.g., RDS) and the CLI falls through to the real AWS endpoint.
Fix: Use a real AWS profile, or switch to LocalStack Pro for the service.

**ExpiredTokenException**
Meaning: The STS session token has expired.
Cause: Temporary credentials (SSO, assumed role, MFA session) expired mid-session.
Fix: Re-authenticate with `aws sso login` or refresh the credential source.

**AuthFailure**
Meaning: Request signature verification failed.
Cause: System clock skew > 5 minutes, or secret key is wrong.
Fix: Sync system clock (`sudo sntp -sS time.apple.com` on macOS). Verify credentials.

**AccessDenied / AccessDeniedException**
Meaning: The caller does not have the required IAM permission.
Cause: Missing IAM policy action, or resource-based policy denies access.
Fix: Check `iam-patterns.md` for the required action. Add it to the IAM policy.

**NoCredentialProviders**
Meaning: No credential source found in the credential chain.
Cause: No profile configured, no env vars set, no instance role.
Fix: Run `aws configure`, set `AWS_PROFILE`, or attach an instance role.

---

## EC2 / Compute Errors

**InvalidAMIID.NotFound**
Meaning: The specified AMI does not exist in this region.
Cause in Cloudblocks: Using placeholder `ami-12345678` which is not registered in LocalStack
or does not exist in the target region. LocalStack may wrap the ID in brackets in its error.
Fix: On LocalStack, use a pre-registered AMI or run `aws ec2 register-image` first.
On real AWS, look up a current AMI ID for the region from the EC2 console or SSM parameter store.

**InvalidSubnetID.NotFound**
Meaning: Subnet ID does not exist or belongs to another account/region.
Cause: Passing empty string for subnet-id (CLI receives `--subnet-id ''`), or stale ID.
Fix: Guard `--subnet-id` to only include it when non-empty. Verify subnet exists in region.

**InvalidGroup.NotFound**
Meaning: Security group ID does not exist.
Cause: Passing empty or stale security group ID.
Fix: Guard `--security-group-ids` to only include when array is non-empty.

**VpcIdNotFound**
Meaning: VPC ID does not exist in this region/account.
Cause: Stale VPC reference, wrong region, or cross-account access without peering.
Fix: Verify VPC exists with `aws ec2 describe-vpcs`.

**InvalidParameterValue**
Meaning: A parameter value is malformed or out of range.
Cause: Broad — could be invalid instance type, bad CIDR, unsupported engine version.
Fix: Check the AWS CLI reference for the specific operation's parameter constraints.

---

## RDS Errors

**DBSubnetGroupNotFoundFault**
Meaning: No DB subnet group found with the specified name (or default).
Cause: Account has no default DB subnet group (common in newer accounts), or
`--db-subnet-group-name` was not provided.
Fix: Create a DB subnet group first (`aws rds create-db-subnet-group`), then provide
its name in the create command via `--db-subnet-group-name`.

**InvalidVPCNetworkStateFault**
Meaning: DB subnet group does not cover enough AZs.
Cause: Subnet group references subnets in only one AZ; RDS requires at least two.
Fix: Add subnets from a second AZ to the DB subnet group.

---

## S3 Errors

**NoSuchBucket**
Meaning: The specified bucket does not exist.
Cause: Bucket name typo, wrong region, or bucket was deleted.
Fix: Verify with `aws s3api list-buckets`. S3 is global but bucket DNS is region-specific.

**BucketAlreadyExists**
Meaning: Bucket name is taken globally (by any AWS account).
Cause: S3 bucket names are globally unique across all accounts.
Fix: Choose a more unique name (include account ID or random suffix).

**BucketAlreadyOwnedByYou**
Meaning: You already own a bucket with this name.
Cause: Create called twice (e.g., optimistic UI retry), or bucket exists from prior run.
Fix: Treat as success — bucket already exists in your account.

---

## General / Throttling Errors

**ThrottlingException / RequestLimitExceeded**
Meaning: Too many API calls in too short a window.
Cause: Parallel scans hitting rate limits. Common on large accounts with many resources.
Fix: Add exponential backoff, reduce scan parallelism, or use paginated calls with delays.

**RequestExpired**
Meaning: Request timestamp is too old (> 15 minutes from server time).
Cause: System clock skew.
Fix: Sync system clock.

**ResourceNotFoundException**
Meaning: The specified resource does not exist.
Cause: Stale reference (resource was deleted), wrong region, or wrong account.
Fix: Verify resource exists with the appropriate `describe-*` command.

**ServiceUnavailable / InternalFailure**
Meaning: AWS-side transient error.
Cause: AWS service disruption or internal error.
Fix: Retry with exponential backoff. Check AWS Service Health Dashboard.
