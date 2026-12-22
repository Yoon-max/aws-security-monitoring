# AWS Security Monitoring

This project documents security controls added to an existing AWS environment. It focuses on identity and access management, audit logging, configuration compliance, S3 encryption, and EC2 monitoring. The screenshots are point-in-time evidence from the project report; they are not a live view of AWS.

The curated project package, architecture diagram, screenshots, and sanitized report are available in [`aws-secure-infrastructure/`](aws-secure-infrastructure/README.md).

> **Repository scope:** This repository contains documentation, screenshots, a conceptual architecture diagram, and a sanitized report. It does not contain infrastructure-as-code or deployment scripts.

## Environment and architecture

The report describes an existing VPC with two public and two private subnets, four EC2 instances, an Internet Gateway, a NAT Gateway, route tables, and security groups. The security services are layered around that environment:

| Area | AWS service | Project status |
|---|---|---|
| Identity and access | IAM users, groups, and policies for administrators, developers, and auditors | Implemented |
| Audit logging | CloudTrail multi-region trail | Implemented |
| Configuration compliance | AWS Config `restricted-ssh` rule | Implemented; evaluation evidence is inconsistent |
| Data protection | S3 default encryption with SSE-KMS and S3 Bucket Key | Implemented |
| Infrastructure monitoring | CloudWatch `StatusCheckFailed` metric, alarm, and dashboard | Implemented; no alarm firing is shown |
| Threat detection | GuardDuty | Planned; not yet deployed |

The intended workflow is: **IAM controls who can act → CloudTrail records activity → AWS Config evaluates resource settings → CloudWatch monitors EC2 health.** GuardDuty is part of the planned model, not a completed control.

## Implemented controls

- **IAM:** The `Admins`, `Developers`, and `Auditors` groups separate responsibilities. The report includes a denied `ec2:RunInstances` attempt by an auditor identity, consistent with limiting administrative actions.
- **CloudTrail:** The `Project-audit-logs` trail is shown as multi-region. The source report marks it as logging.
- **AWS Config:** The `restricted-ssh` rule evaluates security-group SSH exposure. Its purpose is to detect unrestricted SSH access, such as a source of `0.0.0.0/0`.
- **S3 and KMS:** The bucket is configured for default SSE-KMS encryption, with S3 Bucket Key enabled. The evidence also shows an identity denied `s3:GetObject`.
- **CloudWatch:** The `EC2-Status-Failure-Check` alarm uses `StatusCheckFailed >= 1` for one datapoint within one minute. A metric graph and dashboard view are included below.

## Evidence screenshots

### IAM and access denial

The first image shows the three IAM groups. The second shows an EC2 launch denied because the identity lacked the required permission. Identity and account details have been redacted.

![IAM groups for administrators, auditors, and developers](docs/images/iam-groups.png)

![EC2 launch denied by IAM permissions; identifying details redacted](docs/images/iam-ec2-access-denied.png)

### CloudTrail

The visible columns confirm the `Project-audit-logs` trail, its home region, and multi-region setting. The source report marks it as logging; account-specific columns are intentionally omitted from this crop.

![CloudTrail multi-region trail configuration](docs/images/cloudtrail-trail.png)

### AWS Config

The rule detail shows the `restricted-ssh` control. The evaluation summary in the report shows one noncompliant resource and four compliant resources.

![AWS Config restricted-ssh rule](docs/images/config-restricted-ssh-rule.png)

![AWS Config evaluation summary for restricted-ssh](docs/images/config-evaluation.png)

### S3 encryption and access control

The screenshots show default SSE-KMS encryption with S3 Bucket Key enabled, and a denied `s3:GetObject` request. The account number, principal, and request identifiers are redacted.

![S3 default SSE-KMS encryption with Bucket Key enabled; account number redacted](docs/images/s3-sse-kms.png)

![S3 GetObject request denied by identity-based permissions](docs/images/s3-access-denied.png)

### CloudWatch

The metric graph shows the `StatusCheckFailed` threshold and an `OK` alarm state. The report says a dashboard was created, but the supplied image does not show its name or full layout; neither screenshot demonstrates an actual alarm firing.

![CloudWatch StatusCheckFailed alarm and metric graph](docs/images/cloudwatch-status-check-alarm.png)

![StatusCheckFailed metric displayed in CloudWatch](docs/images/cloudwatch-dashboard-metric.png)

## Evidence notes and next steps

- The CloudTrail event JSON elsewhere in the source report shows a `CreateUser` event performed by `Yoon-admin`, with `Gloria-developer` as the user being created. It does not support the report's nearby claim that Gloria was the actor, so this README does not repeat that attribution.
- AWS Config screenshots show different evaluation states: one summary reports a noncompliant resource, while another resource list shows four compliant security groups. Treat the captured status as point-in-time evidence and verify the current evaluation before concluding remediation is complete.
- The CloudWatch graph shows the alarm in `OK` state; it does not prove that the alarm transitioned or that a notification was delivered.
- Complete and validate GuardDuty, remediate any SSH exposure reported by Config and recheck compliance, and test the CloudWatch alarm and its notification path in a controlled manner.
