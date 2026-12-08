# EXPERIMENT 6: Implement Identity Management Using Amazon IAM

## Aim

To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

## Requirements

- AWS Account
- Internet Connection
- Web Browser
- Amazon S3 Bucket

---

## PART A — ACCESS AWS IAM

### Step 1: Login to AWS Management Console

1. Open a web browser.
2. Go to the [AWS Management Console](https://console.aws.amazon.com/).
3. Sign in using the AWS account credentials.
4. Search for **IAM** using the AWS search bar.
5. Open **IAM (Identity and Access Management)**.

**Screenshot 1: AWS IAM Dashboard**

<!-- Add Screenshot 1 here -->
<img width="1916" height="1027" alt="Screenshot 2026-12-08 072315" src="https://github.com/user-attachments/assets/f97a7472-63fa-4ab1-9d58-816661be138b" />


---

## PART B — CREATE AN IAM GROUP

### Step 2: Create an IAM Group

1. In the IAM dashboard, select **User groups** from the left-side menu.
2. Click **Create group**.
3. Enter the group name:

   `cloudSecurity_2026`

4. Do not add users at this stage if the user will be created separately.
5. Click **Create user group**.

The IAM group `cloudSecurity_2026` is now created.

**Screenshot 2: IAM Group Creation**

<!-- Add Screenshot 2 here -->

<img width="1916" height="1027" alt="Screenshot 2026-12-08 072528" src="https://github.com/user-attachments/assets/0bf68f2a-d85e-40cf-ba9d-96f378b2b871" />


---

## PART C — ATTACH AN IAM POLICY TO THE GROUP

### Step 3: Attach an IAM Policy

1. Open the `cloudSecurity_2026` group.
2. Select the **Permissions** tab.
3. Click **Add permissions**.
4. Select **Attach policies directly**.
5. Search for:

   `AmazonS3ReadOnlyAccess`

6. Select the checkbox for `AmazonS3ReadOnlyAccess`.
7. Click **Next** and then **Add permissions**.

The group now has read-only access to Amazon S3.

**Screenshot 3: Attached IAM Policy**

<!-- Add Screenshot 3 here -->
<img width="1916" height="1021" alt="Screenshot 2026-12-08 055613" src="https://github.com/user-attachments/assets/02076f1e-b29c-43ec-9b2e-989a57c33b06" />


---

## PART D — CREATE AN IAM USER

### Step 4: Create an IAM User

1. From the IAM navigation menu, select **Users**.
2. Click **Create user**.
3. Enter the username:

   `student01`

4. Click **Next**.

### Step 5: Add the User to the IAM Group

1. On the Permissions page, select **Add user to group**.
2. Select:

   `cloudSecurity_2026`

3. Click **Next**.
4. Review the configuration.
5. Click **Create user**.

The user `student01` is now a member of the `cloudSecurity_2026` group.

**Screenshot 4: IAM User Creation**

<!-- Add Screenshot 4 here -->
<img width="1917" height="1020" alt="Screenshot 2026-12-08 055941" src="https://github.com/user-attachments/assets/35dee307-d975-439a-9752-56a73f597b8f" />


---

## PART E — VERIFY USER PERMISSIONS

### Step 6: Verify IAM User Permissions

1. Open **IAM → Users**.
2. Click `student01`.
3. Open the **Permissions** tab.
4. Verify that the following policy is displayed:

   `AmazonS3ReadOnlyAccess`

5. Check the **Attached via** column.
6. It should indicate that the policy is attached through:

   `Group: cloudSecurity_2026`

### Permission Hierarchy

The following hierarchy demonstrates how permissions are inherited:

```text
student01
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

**Screenshot 5: User Permissions Verification**

<!-- Add Screenshot 5 here -->
<img width="1917" height="1032" alt="Screenshot 2026-12-08 060332" src="https://github.com/user-attachments/assets/0a905688-cd2e-4114-8b4b-554f573549c2" />


---

## PART F — ENABLE AWS CONSOLE ACCESS

### Step 7: Enable Console Access

Initially, console access for `student01` may be disabled.

1. Open **IAM → Users → student01**.
2. Select **Security credentials**.
3. Locate **Console access / AWS Management Console access**.
4. Enable console access.
5. Create a console password for `student01`.
6. Complete the configuration.

**Note:** Do not share the password with other users.

---

## PART G — LOGIN AS THE IAM USER

### Step 8: Obtain the AWS Account ID

The IAM user login requires the AWS account ID.

1. The AWS account ID is a 12-digit number.
2. It can be found in the AWS account information.
3. Students should use their own AWS account ID when performing this experiment.

**Note:** Use your own AWS account ID. Never publish account credentials or passwords in the repository.

### Step 9: Login as the IAM User

1. Sign out from the current administrator/root session.
2. Open a new browser window or Incognito/Private window.
3. Open the AWS sign-in page.
4. Select **IAM user login**.
5. Enter the AWS account ID.
6. Enter the IAM username:

   `student01`

7. Enter the password created in Step 7.
8. Click **Sign in**.

The AWS Management Console should now open under the IAM user `student01`.

**Screenshot 6: IAM User Login / AWS Console**

<!-- Add Screenshot 6 here -->

<img width="1910" height="1025" alt="Screenshot 2026-12-08 062747" src="https://github.com/user-attachments/assets/2d001c83-06b2-4041-8c24-e6df777f24d3" />

---

## PART H — VERIFY AMAZON S3 ACCESS

### Step 10: Verify Amazon S3 Access

1. After logging in as `student01`, search for **S3**.
2. Open **Amazon S3**.
3. Select **General purpose buckets**.
4. Verify that the previously created S3 bucket is visible.
5. Open the bucket.
6. Verify that the user can view the bucket and its objects.

This confirms that the IAM policy is providing S3 read access, provided the bucket and its resources are accessible under the assigned permissions.

**Screenshot 7: Amazon S3 Access Verification**

<!-- Add Screenshot 7 here -->

<img width="1916" height="1016" alt="Screenshot 2026-12-08 062903" src="https://github.com/user-attachments/assets/03ca019d-978c-47ab-992f-d4a552dc7268" />



---

## PART I — VERIFY LEAST-PRIVILEGE ACCESS

### Step 11: Verify Read-only Permissions

The user `student01` has been assigned the following policy:

`AmazonS3ReadOnlyAccess`

Therefore, the user should have read access but should not have permission to perform unauthorized S3 write/delete operations.

For testing:

1. Open the S3 bucket as `student01`.
2. Observe the available operations.
3. Do not delete any existing object.
4. If you test an upload operation, do not use an important file.
5. The actual permission check occurs when AWS attempts the S3 operation.
6. A read-only user should receive an **Access Denied** response for unauthorized write/delete operations.

**Important:** The S3 console may display an Upload button even when the user does not have permission to complete the upload. The presence of the button alone does not prove that upload permission exists.

**Screenshot 8: Read-only Permission Verification**

<!-- Add Screenshot 8 here -->
<img width="1911" height="1031" alt="Screenshot 2026-12-08 063619" src="https://github.com/user-attachments/assets/f37ed9b8-8908-4225-a124-7623c22fd534" />



---

## EXPECTED RESULT

The IAM group `cloudSecurity_2026` is successfully created and assigned the `AmazonS3ReadOnlyAccess` policy.

The IAM user `student01` is successfully created, added to the group, and provided with AWS Management Console access.

The user can log in to AWS and access the assigned S3 resources according to the permissions inherited from the group.

---

## RESULT

Thus, Identity and Access Management (IAM) was successfully implemented in AWS by creating an IAM group, assigning an S3 read-only policy, creating an IAM user, enabling console access, and verifying permission-based access to Amazon S3.

---



