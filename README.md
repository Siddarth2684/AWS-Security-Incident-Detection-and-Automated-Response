# AWS Security Incident Detection and Automated Response

Automated Cloud Security Incident Response System using GuardDuty, CloudWatch, and Lambda.


![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Security](https://img.shields.io/badge/Domain-Cloud%20Security-blue)
![Python](https://img.shields.io/badge/Code-Python-green)
![Serverless](https://img.shields.io/badge/Architecture-Serverless-red)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

Project Overview

This project demonstrates an automated cloud security incident detection and response system built within Amazon Web Services. The goal is to simulate a real-world security incident involving a compromised IAM user account accessed by malicious IP addresses and automatically mitigate the threat.

The solution uses AWS-native security and monitoring services to detect suspicious activity, trigger automated workflows, and disable compromised accounts, reducing response time and minimizing potential damage.

This project highlights how cloud-native security automation can improve an organization's ability to detect and respond to cyber threats in real time.

**Architecture**
**Services Used**

. AWS GuardDuty – Threat detection service that monitors AWS environments for malicious activity.

. Amazon CloudWatch – Captures GuardDuty findings and triggers event-based workflows.

. AWS Lambda – Serverless function used to automate incident response actions.

. AWS Identity and Access Management (IAM) – Manages users and access permissions.

**Workflow**

1 Threat Simulation

    A simulated malicious IP attempts to access an IAM user account.

2 Threat Detection

    AWS GuardDuty identifies suspicious login activity.

3 Finding Generation

    GuardDuty generates a security finding indicating possible unauthorized access.

4 Event Trigger

    The finding is sent to Amazon CloudWatch Events.

5 Automated Response

    CloudWatch triggers an AWS Lambda function.

6 Mitigation Action

    The Lambda function automatically deactivates or disables the compromised IAM user account.

**Key Features**

 . Automated cloud threat detection

 . Real-time incident response

 . Serverless security automation

 . Simulated IAM compromise scenario

 . Reduced manual intervention in security operations

**Learning Objectives**

This project demonstrates:

. Cloud security monitoring

. Automated incident response

. Event-driven security architecture

. Serverless security operations in AWS

. Practical implementation of Security Operations (SecOps) in cloud environments

**Use Cases**

This architecture can help organizations:

Detect unauthorized access attempts

Respond to credential compromise

Reduce security response time

Improve cloud security posture

Future Improvements

Integration with AWS Security Hub for centralized security findings.

Notification system using Amazon Simple Notification Service.

Logging and auditing with AWS CloudTrail.

Slack/email alerts for security teams.

**Skills Demonstrated**

  . Cloud Security

  . AWS Security Services

  . Incident Response Automation

  . Serverless Architecture

  . Security Monitoring

  . IAM Security Management
