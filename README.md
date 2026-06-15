# AWS IAM Least Privilege Access Control Project

## Overview

This project demonstrates the implementation of AWS Identity and Access Management (IAM) using the Principle of Least Privilege (PoLP).

The solution was designed to provide users with only the permissions required to perform their job responsibilities while restricting unauthorized administrative actions.

---

## Skills Demonstrated

* AWS Identity and Access Management (IAM)
* Principle of Least Privilege (PoLP)
* Role-Based Access Control (RBAC)
* IAM Users and Groups
* Custom IAM Policies
* Access Validation and Security Testing
* Cloud Security Best Practices

---

## Architecture

```text
IAM Users
    ↓
IAM Groups
    ↓
IAM Policies
    ↓
AWS Resources
```

---

## Environment Configuration

### IAM Groups

* IAM-LP-Admins

  * Full administrative access

* IAM-LP-Developers

  * Limited development access

* IAM-LP-Auditors

  * Read-only monitoring and audit access

### IAM Users

* iam-lp-admin-user

  * Assigned to IAM-LP-Admins

* A-Sola-lp-developer-user

  * Assigned to IAM-LP-Developers

* B-Sola-lp-auditor-user

  * Assigned to IAM-LP-Auditors

---

## Security Controls Implemented

### Administrator Access

* Full IAM administration
* User management
* Group management
* Policy management

### Developer Access

* Access to approved AWS resources
* Restricted from IAM administration
* Denied unauthorized privilege escalation

### Auditor Access

Read-only access granted to:

* Amazon CloudWatch
* AWS IAM (Read)
* AWS CloudTrail (Read)
* Amazon S3 (Read)

Explicitly denied:

* IAM user creation
* IAM policy modification
* IAM privilege management

---

## Validation Results

Validation Test 1

* Admin user successfully manages IAM resources
* Result: PASS

Validation Test 2

* Developer accesses approved resources
* Result: PASS

Validation Test 3

* Developer denied unauthorized IAM actions
* Result: PASS

Validation Test 4

* Auditor accesses CloudWatch monitoring resources
* Result: PASS

Validation Test 5

* Auditor denied IAM user creation
* Result: PASS

---

## Project Screenshots

### 1. IAM Groups Created

![IAM Groups](screenshots/01-least-privilege-iam-groups-overview.png)

### 2. Auditor Policy Configuration

![Auditor Policy](screenshots/02-auditor-policy-creation-review.png)

### 3. Admin Group Assignment

![Admin Group Assignment](screenshots/03-admin-group-assignment.png)

### 4. Admin User Creation

![Admin User Creation](screenshots/04-admin-user-creation-review.png)

### 5. Developer Resource Access Validation

![Developer Access](screenshots/05-developer-ec2-access-validation.png)

### 6. Developer IAM Access Denied

![Developer IAM Denied](screenshots/06-developer-iam-access-denied-validation.png)

### 7. Auditor CloudWatch Read Access

![Auditor CloudWatch Access](screenshots/07-auditor-cloudwatch-read-access.png)

### 8. Auditor User Creation Denied

![Auditor User Creation Denied](screenshots/08-auditor-user-creation-denied.png)

---

## Key Takeaways

* Implemented least-privilege access controls using AWS IAM.
* Designed role-based access using IAM groups.
* Created custom policies aligned with job responsibilities.
* Validated permissions through real-world testing.
* Demonstrated AWS security best practices commonly used in enterprise environments.

---

## Technologies Used

* AWS IAM
* Amazon EC2
* Amazon CloudWatch
* AWS CloudTrail
* Amazon S3
* AWS Management Console

---

## Status

Project Completed

All access controls were implemented and validated successfully.
