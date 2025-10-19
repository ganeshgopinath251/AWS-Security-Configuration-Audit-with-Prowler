
# AWS Security Audit and Remediation Project

## 1. Project Overview and Tooling

### Objective
To audit a live AWS environment against security best practices (specifically focusing on the CIS Foundations Benchmark) and remediate critical configuration flaws, emphasizing the **Principle of Least Privilege (PoLP)**.

### Tools Used
* **AWS CLI:** For manual verification and remediation steps.
* **Prowler:** Used as the primary Cloud Security Posture Management (CSPM) tool for detection and verification.
* **AWS Services:** IAM, S3, EC2 (as context for findings).

### Skills Demonstrated
Cloud Security Posture Management (CSPM), Auditing, Vulnerability Analysis, Remediation, PoLP Enforcement, and Version Control.

---

## 2. Critical Finding 1: S3 Public Exposure (Data Confidentiality Risk)

### Finding
* **Prowler Check:** `s3_bucket_level_public_access_block` **FAILED**
* **Affected Resource:** S3 bucket `[audit-risk-data-1234]`
* **Risk:** Direct exposure of organizational data to the public internet, leading to a catastrophic data breach and loss of confidentiality.

### Proof (Before Remediation)
A Prowler report indicating the public access misconfiguration.
![Screenshot showing the S3 check as FAIL](s3 bucket fail.png)

### Remediation
1.  Accessed the AWS Management Console and navigated to the S3 bucket `[audit-risk-data-1234]`.
2.  Selected the **Permissions** tab.
3.  Under **Block Public Access**, verified that all four settings were **disabled**.
4.  **Enabled** all four "Block Public Access" settings: `Block public access to buckets and objects granted through new access control lists (ACLs)`, `Block public access to buckets and objects granted through any access control lists (ACLs)`, `Block public access to buckets and objects granted through new public bucket or access point policies`, and `Block public and cross-account access to buckets and objects through any public bucket or access point policies`.
5.  Saved changes, confirming the bucket policy was updated to enforce private access.

### Verification (After Remediation)
A subsequent Prowler scan was run, confirming the misconfiguration was resolved.
![Screenshot of the new Prowler report showing the S3 check as PASS](s3_pass.png)

---

## 3. Critical Finding 2: IAM Excessive Privilege (PoLP Violation)

### Finding
* **Prowler Check:** `iam_admin_users` **FAILED**
* **Affected Resource:** IAM User `admin-risk`
* **Risk:** This resource violates the **Principle of Least Privilege (PoLP)**. The user is attached to the `AdministratorAccess` managed policy, giving an attacker full, unrestricted control over the entire AWS account if the user's credentials are compromised.

### Recommendation
The user `admin-risk` must be immediately removed, or the highly permissive `AdministratorAccess` policy must be replaced with a **custom, least-privilege policy** granting *only* the specific permissions required for the user's role (e.g., restricted ReadOnlyAccess for monitoring tasks).

---

## 4. Conclusion and Next Steps

### Summary
This project successfully demonstrated the critical security loop: **Detect** (using Prowler) $\rightarrow$ **Analyze** (identifying S3 and IAM risks) $\rightarrow$ **Remediate** (fixing the S3 public access) $\rightarrow$ **Verify** (running Prowler again to confirm PASS status). The focus on PoLP and data confidentiality highlights practical security implementation in a cloud environment.

### Cloud Safety Reminder
The AWS sandbox environment used for this audit and remediation was **immediately torn down (deleted)** after verification was complete to prevent any accidental usage charges.
