# AWS Secure Infrastructure

This directory packages the project architecture, selected evidence screenshots, and source report. It documents security controls applied to an existing AWS environment; it does not contain infrastructure-as-code or deployment scripts. Screenshots are point-in-time evidence, not a live view of AWS.

## Architecture

![Conceptual AWS secure infrastructure diagram](architecture/aws-secure-infrastructure.png)

The diagram shows a VPC with public and private subnets, EC2 instances, an Internet Gateway, a NAT Gateway, route tables, security groups, and an encrypted S3 bucket. GuardDuty appears in the conceptual design but was planned, not deployed.

## Implemented controls

| Area | Implementation | Evidence status |
|---|---|---|
| Identity and access | IAM users and separate Admins, Developers, and Auditors groups with distinct policies | Implemented |
| Audit logging | Multi-region CloudTrail trail named `Project-audit-logs` | Trail is shown logging |
| Configuration compliance | AWS Config rule `restricted-ssh` for detecting unrestricted SSH exposure | Implemented; evaluation snapshots differ |
| Data protection | S3 default encryption with SSE-KMS and S3 Bucket Key enabled | Implemented |
| Infrastructure monitoring | CloudWatch `StatusCheckFailed` metric, alarm, and reported dashboard | Implemented; captured alarm state is `OK` |
| Threat detection | GuardDuty | Planned; not deployed |

## Evidence screenshots

### IAM

The group and user views show the three access roles. The policy screenshots show distinct permissions for administrators, developers, and auditors.

![IAM groups and users](screenshots/iam-groups-users.png)

![IAM role policy evidence](screenshots/iam-permissions.png)

### CloudTrail

The trail screenshot shows its name, home region, and multi-region setting. The report marks it as logging. The event record shows a `CreateUser` action by `Yoon-admin` with `Gloria-developer` as the created user; this conflicts with nearby report text that attributes the action to Gloria.

![CloudTrail trail configuration](screenshots/cloudtrail-trail.png)

![CloudTrail CreateUser event with account and credential identifiers redacted](screenshots/cloudtrail-logs.png)

### AWS Config

The rule details describe a control to disallow Internet SSH and show alias `AWS-GR_RESTRICTED_SSH`. The report's configuration screenshot also names `INCOMING_SSH_DISABLED`; verify the live rule because the captured identifiers differ. One evaluation summary reports one noncompliant resource and four compliant resources, while another screenshot shows a different resource-level compliance snapshot.

![AWS Config restricted-ssh rule](screenshots/config-rule.png)

![AWS Config compliance summary](screenshots/config-compliance.png)

### S3 encryption and access

The screenshot shows default SSE-KMS encryption with S3 Bucket Key enabled. The source report also records an identity-based denial of `s3:GetObject`. Account and key identifiers are redacted.

![S3 default encryption and Bucket Key setting](screenshots/s3-encryption.png)

### CloudWatch

The `EC2-Status-Failure-Check` alarm uses `StatusCheckFailed >= 1` for one datapoint within one minute. The captured alarm state is `OK`; the evidence does not show an alarm firing or a notification being delivered. The supplied dashboard image is a metric graph view, not a full dashboard layout.

![CloudWatch alarm settings with instance and account identifiers redacted](screenshots/cloudwatch-alarm.png)

![CloudWatch StatusCheckFailed metric and threshold](screenshots/cloudwatch-metric.png)

![CloudWatch metric graph view](screenshots/cloudwatch-dashboard.png)

## Report and next steps

The [sanitized project report](documentation/AWS-Secure-Infrastructure-Report.pdf) preserves all 26 pages. Account, key, request, and host identifiers and the encoded authorization message were removed from captured screens before adding the report here.

Recommended follow-up: re-evaluate the current AWS Config findings and remediate any unrestricted SSH rule, test the CloudWatch alarm and notification path, and deploy and validate GuardDuty if it remains in scope.
