# Project 2: EC2 Instance Launch with Enforced Tagging Policy Using AWS

## 📌 Project Overview

In real-world AWS environments, resource tagging is critical for **cost management, ownership tracking, security, and governance**.  
This project demonstrates how to **enforce mandatory tagging for EC2 instances** using **AWS Organizations, Tag Policies, and Service Control Policies (SCPs)**.

The project ensures that **EC2 instances cannot be launched unless specific tags are provided**, helping organizations maintain standardization and accountability.

---

## 🎯 Objectives

- Understand and apply **AWS tagging best practices**
- Configure and validate **AWS Tag Policies**
- Enforce mandatory tags using **Service Control Policies (SCP)**
- Prevent EC2 instance creation when required tags are missing
- Successfully launch EC2 instances only when all required tags are provided

---

## 🧠 AWS Services Used

- **Amazon EC2**
- **AWS Organizations**
- **AWS Tag Policies**
- **Service Control Policies (SCP)**
- **AWS IAM**

> **Note:**  
> Tag Policies only validate tag standards.  
> **Actual enforcement (blocking EC2 launch)** is achieved using **SCPs**.

---

## 🏷️ Required Tags

Every EC2 instance must include the following tags **at launch time**:

| Tag Key  | Example Value |
|--------|---------------|
| Name | Rahul |
| emailID | rahul@gmail.com |
| phoneNo | 9876543210 |
| Place | Pune |

### Purpose of Tags

- **Name** → Resource identification
- **emailID / phoneNo** → Owner contact information
- **Place** → Location and cost grouping

---

## 🛠️ Step-by-Step Implementation

### Step 1: Enable AWS Organizations

1. Open **AWS Management Console**
2. Search for **AWS Organizations**
3. Click **Create organization**
4. Choose **All features**

This enables the use of **Tag Policies and SCPs**.

---

### Step 2: Create a Tag Policy (Validation Layer)

1. Go to **AWS Organizations**
2. Navigate to **Policies → Tag policies**
3. Click **Create tag policy**
4. Paste the following JSON:

```json
{
  "tags": {
    "Name": {
      "tag_key": {
        "@@assign": "Name"
      },
      "tag_value": {
        "@@assign": ["Rahul"]
      },
      "enforced_for": {
        "@@assign": ["ec2:instance"]
      }
    },
    "emailID": {
      "tag_key": {
        "@@assign": "emailID"
      },
      "enforced_for": {
        "@@assign": ["ec2:instance"]
      }
    },
    "phoneNo": {
      "tag_key": {
        "@@assign": "phoneNo"
      },
      "enforced_for": {
        "@@assign": ["ec2:instance"]
      }
    },
    "Place": {
      "tag_key": {
        "@@assign": "Place"
      },
      "tag_value": {
        "@@assign": ["Pune"]
      },
      "enforced_for": {
        "@@assign": ["ec2:instance"]
      }
    }
  }
}
```
5. Save the policy as:

    **EC2-Required-Tags-Policy**

6. Attach the policy to the **Root OU or target account**

✔ This validates required tags but does not block EC2 creation yet


-----
### Step 3: Create Service Control Policy (Enforcement Layer)

1.Go to **AWS Organizations → Policies**

2.Select **Service Control Policies**

3.Click **Create policy**

4.Paste the following SCP JSON:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyEC2LaunchWithoutTags",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "Null": {
          "aws:RequestTag/Name": "true",
          "aws:RequestTag/emailID": "true",
          "aws:RequestTag/phoneNo": "true",
          "aws:RequestTag/Place": "true"
        }
      }
    }
  ]
}
```
![](./Images/Screenshot%202025-12-13%20110150.png)
5. Save the policy as:

   **Deny-EC2-Without-Required-Tags**

6. Attach the SCP to the Root OU or specific AWS account

✔ Tag enforcement is now active


![](./Images/Screenshot%202025-12-13%20110838.png)

---

## 🧪 Testing the Policy

### ❌ Test Case 1: Launch EC2 Without Tags

Attempt to launch an EC2 instance **without adding tags**

Result: **EC2 launch fails**

**Error Message (Example):**

```
You are not authorized to perform this operation.
Missing required tags: Name, emailID, phoneNo, Place
```

---

### ✅ Test Case 2: Launch EC2 With Required Tags

- Launch EC2 instance with all mandatory tags

- Result: EC2 instance launches successfully

---

### 🔍 Verification

1. Go to **EC2 → Instances**

2. Select the running instance

3. Open the Tags tab

4. Verify all required tags are present

![](./Images/Screenshot%202025-12-13%20121153.png)

Without tag:
![](./Images/Screenshot%20(250).png)

With tag:
![](./Images/Screenshot%20(252).png)

---

## 📊 Outcome

- ✔ Mandatory tags enforced

- ✔ EC2 launch blocked without tags

- ✔ EC2 allowed only when tags are provided

- ✔ Improved governance and cost control

---
## 🏁 Conclusion

This project demonstrates a real-world AWS governance use case where mandatory tagging is enforced to ensure accountability, cost optimization, and security. It reflects best practices followed in enterprise AWS environments.
