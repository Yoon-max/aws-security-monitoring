# AWS Secure Infrastructure Project

**Project 2 – Secure, Audit, Detect and Monitor an AWS Environment**

This project builds on an existing AWS VPC infrastructure and introduces security, auditing, configuration compliance, data protection, and infrastructure monitoring.

The main objective was to move beyond simply deploying functional cloud infrastructure and demonstrate how AWS services can be used together to improve the security, visibility, and accountability of an environment.

---

## 1. Project Objectives

The project focused on the following objectives:

- **Identity and Access Management:** Implement role-based access and the principle of least privilege using IAM.
- **Accountability and Auditing:** Use AWS CloudTrail to record and investigate account activity.
- **Configuration Compliance:** Use AWS Config to identify insecure configurations, including unrestricted SSH access.
- **Data Protection:** Protect stored data using Amazon S3 server-side encryption with an AWS-managed key.
- **Infrastructure Monitoring:** Use Amazon CloudWatch to monitor EC2 health, configure alarms, and create a monitoring dashboard.
- **Security Integration:** Understand how AWS security and monitoring services work together to support cloud operations.

---

## 2. AWS Architecture

The project builds on an existing VPC environment containing:

- One Virtual Private Cloud (VPC)
- Two public subnets
- Two private subnets
- Four EC2 instances
- Internet Gateway
- NAT Gateway
- Route tables
- Security groups

The security and monitoring layer was added around this existing infrastructure.

**Architecture Diagram**

![AWS Secure Infrastructure Architecture](aws-secure-infrastructure/architecture/aws-secure-infrastructure.png)

---

## 3. AWS Services Used

| AWS Service | Purpose |
|---|---|
| AWS IAM | Identity and access management |
| AWS CloudTrail | Recording and investigating AWS account activity |
| AWS Config | Evaluating resource configurations for compliance |
| Amazon S3 | Encrypted data storage |
| AWS KMS | AWS-managed encryption key |
| Amazon CloudWatch | EC2 health monitoring, alarms, and dashboards |
| Amazon EC2 | Hosting the existing infrastructure |
| Amazon VPC | Network isolation and infrastructure organization |
| Amazon GuardDuty | Planned threat-detection component |

---

## 4. Implementation

### 4.1 Identity and Access Management

Created IAM users and groups to separate access according to responsibilities:

- Cloud Administrator
- Developer
- Security/Audit User

The implementation focused on limiting permissions according to assigned responsibilities rather than granting every user unrestricted administrative access.

### 4.2 Accountability and Auditing

Created an AWS CloudTrail trail to capture account activity.

Used an IAM user named `Gloria-developer` to perform an administrative action and reviewed the resulting CloudTrail records.

The audit information provides visibility into:
- Identity responsible for the action.
- Action performed.
- Time of the event.
- Affected AWS resource.

### 4.3 Configuration Compliance

Used AWS Config to evaluate security group configurations against an SSH security requirement.

The configuration check focused on identifying unrestricted SSH access (`0.0.0.0/0`).

The identified configuration could then be corrected by restricting SSH access to an approved source.

### 4.4 Data Protection

Created an Amazon S3 bucket and enabled server-side encryption using an AWS-managed key.

This demonstrates how data stored in S3 can be protected at rest without requiring manual management of the underlying encryption key.

### 4.5 Infrastructure Monitoring

Implemented Amazon CloudWatch monitoring using the `StatusCheckFailed` EC2 metric.

Created a CloudWatch alarm named:

`EC2-Status-Failure-Check`

The alarm was configured to monitor EC2 status-check failures and provide a visible indication when the defined threshold is reached.

A CloudWatch dashboard was also created to provide a centralized view of the monitoring information.

---

## 5. Challenges Encountered and Lessons Learned

This project involved more than configuring services. Troubleshooting was an important part of the implementation.

| Challenge | What I Learned / How I Addressed It |
|---|---|
| CloudTrail events were not appearing where expected. | Investigated the region configuration and learned the importance of regional event visibility and trail configuration. |
| IAM inline policy character limit was exceeded. | Learned to simplify IAM policies and organize permissions more effectively. |
| CloudWatch dashboard initially displayed no data. | Learned to verify metric selection, resource association, and monitoring configuration rather than assuming that creating a dashboard automatically populates it. |
| Unrestricted SSH access needed to be addressed. | Used AWS Config to evaluate the security configuration and applied a more restrictive SSH access rule. |

These challenges reinforced the importance of troubleshooting, understanding AWS service behaviour, and validating configurations after implementation.

---

## 6. Screenshots and Evidence

The following screenshots document the implementation and configuration of the project.

### IAM – Identity and Access Management

![IAM Groups and Users](aws-secure-infrastructure/screenshots/iam-groups-users.png)

![IAM Permissions](aws-secure-infrastructure/screenshots/iam-permissions.png)

### CloudTrail – Auditing

![CloudTrail Trail](docs/images/cloudtrail-trail.png)

![CloudTrail Event History](aws-secure-infrastructure/screenshots/cloudtrail-logs.png)

### AWS Config – Compliance

![AWS Config Rule](aws-secure-infrastructure/screenshots/config-rule.png)

![SSH Compliance Evaluation](aws-secure-infrastructure/screenshots/config-compliance.png)

### S3 – Data Protection

![S3 Encryption Configuration](aws-secure-infrastructure/screenshots/s3-encryption.png)

### CloudWatch – Infrastructure Monitoring

![CloudWatch Alarm Configuration](docs/images/Alarm-Configurations.png)

![EC2 StatusCheckFailed Metric](docs/images/cloudwatch-status-check-alarm.png)

![CloudWatch Monitoring Dashboard](docs/images/cloudwatch-dashboard-metric.png)

---

## 7. Project Status and Future Improvements

The core implementation covered identity and access management, auditing, configuration compliance, S3 encryption, and EC2 monitoring.

**Future improvements:**

- Complete Amazon GuardDuty configuration and validate its operational status.
- Explore automated responses to security and compliance findings.
- Extend monitoring to cover additional EC2 performance metrics.
- Improve security visibility through further integration of AWS security services.

---

## 8. Key Takeaways

This project strengthened my understanding of how AWS services contribute to cloud security and operations.

Some of my key takeaways include:

- Applying least privilege is essential when managing cloud identities.
- CloudTrail provides valuable accountability and investigation capabilities.
- AWS Config helps identify configurations that do not meet security requirements.
- Encryption at rest is an important part of protecting cloud data.
- CloudWatch provides visibility into infrastructure health and supports proactive monitoring.
- Individual AWS services become more useful when integrated into a broader security model.

**Overall, this project helped me move from deploying cloud infrastructure to thinking more about how to secure, monitor, investigate, and maintain it.**

---

## 9. Technologies and Tools

`Amazon Web Services` `IAM` `VPC` `EC2` `CloudTrail` `AWS Config` `S3` `KMS` `CloudWatch` `AWS Architecture Icons` `draw.io`

