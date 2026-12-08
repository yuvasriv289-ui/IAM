# EXPERIMENT NO. 6 – LOGIN INTO AWS AND IMPLEMENT IDENTITY MANAGEMENT USING AMAZON IAM
## Name           : Preetha K
## Register number: 212224100044

## AIM

To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

## REQUIREMENTS

- AWS Account
- Internet Connection
- Web Browser
- Amazon S3 Bucket

---

## PART A – ACCESS AWS IAM

### Step 1: Login to AWS Management Console

1. Open a web browser.
2. Go to the AWS Management Console.
3. Sign in using your AWS account credentials.
4. Search for **IAM** using the AWS search bar.
5. Select **IAM (Identity and Access Management)**.

**Screenshot 1 – AWS IAM Dashboard**

<img width="1916" height="1027" alt="Screenshot 2026-12-08 072315" src="https://github.com/user-attachments/assets/d71abb81-3f22-4280-9f99-88327b2889b9" />




---

## PART B – CREATE AN IAM GROUP

### Step 2: Create an IAM Group

1. In the IAM dashboard, select **User groups** from the left menu.
2. Click **Create group**.
3. Enter the group name:

   `cloudSecurity_2026`

4. Do not add users at this stage.
5. Click **Create group**.

The IAM group `cloudSecurity_2026` is created.

**Screenshot 2 – IAM Group Creation**

<img width="1916" height="1027" alt="image" src="https://github.com/user-attachments/assets/9cb521e0-f068-4d61-9432-b3d6fd3e3aca" />


### Step 3: Attach an IAM Policy to the Group

1. Open the `cloudSecurity_2026` group.
2. Select the **Permissions** tab.
3. Click **Add permissions**.
4. Select **Attach policies directly**.
5. Search for:

   `AmazonS3ReadOnlyAccess`

6. Select the checkbox next to the policy.
7. Click **Next** and then **Add permissions**.

The group is now assigned read-only access to Amazon S3.

**Screenshot 3 – Attached IAM Policy**

<img width="1917" height="1030" alt="Screenshot 2026-12-08 055557" src="https://github.com/user-attachments/assets/0b69f76c-7bb6-40c6-9459-ba59419c9f2f" />



---

## PART C – CREATE AN IAM USER

### Step 4: Create an IAM User

1. From the IAM menu, select **Users**.
2. Click **Create user**.
3. Enter the username:

   `student-158`

4. Click **Next**.

**Screenshot 4 – IAM User Creation**

<img width="1917" height="1020" alt="Screenshot 2026-12-08 055941" src="https://github.com/user-attachments/assets/d2e915cd-222e-4ad4-b69e-14cbe5036d89" />


### Step 5: Add the User to the IAM Group

1. On the Permissions page, select **Add user to group**.
2. Select the group:

   `cloudSecurity_2026`

3. Click **Next**.
4. Review the details.
5. Click **Create user**.

The user `student-158` is now a member of the `cloudSecurity_2026` group.

**Screenshot 5 – User Added to Group**

<img width="1891" height="971" alt="image" src="https://github.com/user-attachments/assets/1d587538-a60e-4c80-90a7-3edc057bb23d" />


---

## PART D – VERIFY IAM PERMISSIONS

### Step 6: Verify User Permissions

1. Open **IAM → Users**.
2. Click `student-158`.
3. Open the **Permissions** tab.
4. Check whether the following policy is displayed:

   `AmazonS3ReadOnlyAccess`

5. Check the **Attached via** column.
6. Verify that the policy is attached through the group `cloudSecurity_2026`.

The permission structure is:

```text
student-158
     |
     v
cloudSecurity_2026
     |
     v
AmazonS3ReadOnlyAccess
     |
     v
Amazon S3 Read-only Access
```

**Screenshot 6 – User Permissions Verification**

<img width="1910" height="1025" alt="Screenshot 2026-12-08 062747" src="https://github.com/user-attachments/assets/7ad6156f-cca0-4971-8b64-1734b06b3974" />

### Step 7: Enable Console Access

1. Open **IAM → Users → student-158**.
2. Select **Security credentials**.
3. Find **AWS Management Console access**.
4. Enable console access if it is disabled.
5. Create or reset the console password if required.
6. Complete the configuration.

Console access should show **Enabled**.

**Note:** Keep the password safe and do not share it with others.

**Screenshot 7 – Console Access Configuration**

<img width="1855" height="1023" alt="image" src="https://github.com/user-attachments/assets/ab828348-e299-4f0a-b7f8-1debb303a93d" />


---

## PART E – LOGIN AS IAM USER

### Step 8: Obtain the AWS Account ID

1. Open the AWS Management Console.
2. Click the account name in the top-right corner.
3. Find the **AWS Account ID**.
4. Copy the 12-digit account ID.

Use your own AWS account ID for this experiment.

**Screenshot 8 – AWS Account ID**

<img width="1910" height="1025" alt="Screenshot 2026-12-08 062747" src="https://github.com/user-attachments/assets/0fea2f4e-b28a-4511-9166-f502fac4421b" />

### Step 9: Login as the IAM User

1. Open a new browser window or Incognito window.
2. Visit the [AWS Sign-in Page](https://signin.aws.amazon.com/console).
3. Select **IAM user** login.
4. Enter your AWS Account ID.
5. Enter the IAM username:

   `student-158`

6. Enter the configured password.
7. Click **Sign in**.
8. Complete the password change if prompted.

The AWS Management Console should open under the IAM user `student-158`.

**Screenshot 9 – IAM User Login**

<img width="1916" height="1016" alt="Screenshot 2026-12-08 062903" src="https://github.com/user-attachments/assets/4cb5a6dc-a9f7-4c5d-8a4d-cb9df7953e70" />


---

## PART F – VERIFY AMAZON S3 ACCESS

### Step 10: Verify Amazon S3 Access

1. After logging in as `student-158`, search for **S3**.
2. Open Amazon S3.
3. Select **General purpose buckets**.
4. Check whether the previously created S3 bucket is visible.
5. Open the bucket.
6. Check whether you can view the bucket and its objects.

This confirms that the IAM policy provides S3 read access.

**Screenshot 10 – S3 Bucket Access**

<img width="1911" height="1031" alt="Screenshot 2026-12-08 063619" src="https://github.com/user-attachments/assets/ac3a1b07-585d-44af-9a4a-ac82c837c5b7" />


### Step 11: Verify Least-Privilege Access

The user `student-158` has been assigned the policy:

`AmazonS3ReadOnlyAccess`

Therefore, the user can view S3 data but cannot upload, modify, or delete objects through this policy.

For testing:

1. Open the S3 bucket as `student-158`.
2. Check the available operations.
3. Do not delete any existing objects.
4. If testing an upload, use a harmless test file.
5. Attempt the upload.
6. Check whether AWS displays an **Access Denied** message.

**Important:** The S3 console may display an Upload button even when the user does not have permission. The actual permission check happens when AWS attempts the upload.

**Screenshot 11 – Access Denied Verification**

<img width="1917" height="1033" alt="Screenshot 2026-12-08 070918" src="https://github.com/user-attachments/assets/6582f478-e855-40c4-8ff6-6efb48eccd96" />



---

## PART G – PERMISSION VERIFICATION TABLE

| Parameter | Configuration |
|---|---|
| IAM Group | cloudSecurity_2026 |
| IAM User | student-01 |
| Attached Policy | AmazonS3ReadOnlyAccess |
| Policy Attachment | Through IAM Group |
| Console Access | Enabled |
| S3 Read Access | Allowed |
| S3 Upload Access | Denied |
| S3 Delete Access | Denied |

---

## RESULT

Thus, Identity and Access Management (IAM) was implemented in AWS by creating an IAM group, assigning the `AmazonS3ReadOnlyAccess` policy, creating an IAM user, enabling console access, and adding the user to the group.

The user's permissions were checked through the IAM Permissions page. The experiment demonstrates how AWS IAM provides user management, group-based permissions, and read-only access control for Amazon S3.
