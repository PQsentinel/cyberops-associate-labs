# Lab 07: Create User Accounts

## Overview
This lab explores local Windows user account management, account permissions, group membership, and privilege modification.

The practical exercises demonstrate how Windows controls access to system resources through user accounts and security groups.

## Objectives
- Create a new local user account.
- Review user account properties and permissions.
- Examine local group membership.
- Modify account privileges.
- Remove administrative privileges and delete a local account.

## Environment
- Operating System: Windows 10
- Account used: Existing local administrator account
- Test account: User1
- Tool: Windows Control Panel and Computer Management

## Part 1: Creating a New Local User Account

### Activities
1. Created a new local account named `User1`.
2. Confirmed that it was a Standard user account.
3. Successfully logged in using the new account.
4. Inspected the NTFS permissions on the `User1` profile folder.
5. Attempted to access the original administrator account's profile folder and received an access-denied notification.
6. Returned to the original administrator account and inspected its profile folder permissions.

### Question 1
**What type of user account did you just create?**

A local Standard user account that is not linked to a Microsoft account.

### Question 2
**Which groups or users have full control of the User1 folder?**

- SYSTEM
- User1
- Administrators

### Question 3
**Were you able to access the original user's folder? Explain.**

No. Windows denied access because User1 did not have sufficient permissions to access the original user's personal folder.

### Question 4
**Which groups or users have full control of the original user's folder?**

- SYSTEM
- Administrators

## Part 2: Reviewing User Account Properties

### Activities
Used Computer Management to inspect local user accounts and their group memberships.

### Question 5
**Which group is User1 a member of?**

Users.

### Question 6
**Which group is the original user a member of?**

- Administrators
- Users

## Part 3: Modifying Local User Accounts

### Activities
1. Changed User1 from a Standard user to an Administrator.
2. Verified its membership in the Administrators and Users groups.
3. Removed User1 from the Administrators group.
4. Verified that User1 returned to Standard user privileges.
5. Deleted the User1 account.

### Question 7
**Which groups does User1 belong to after changing its account type?**

- Administrators
- Users

### Question 8
**What is another way to delete a user account?**

Through Control Panel → User Accounts → Manage another account.

## Reflection Questions

### 1. Why is it important to protect all accounts with strong passwords?

Strong passwords help prevent unauthorized access by making brute-force attacks and password-guessing attempts more difficult. They protect sensitive information, reduce the risk of account compromise, and prevent attackers from gaining access to system resources.

### 2. Why would you create a user with Standard privileges?

A Standard user account limits the resources and system operations a user can access or perform. This follows the Principle of Least Privilege, reducing the risk of accidental system changes, unauthorized access, and damage caused by malicious activities.

## Key Security Concepts Learned

- Local user account management
- Standard and Administrator privileges
- NTFS file and folder permissions
- Windows security groups
- Access control
- Principle of Least Privilege (PoLP)
- Privilege escalation and privilege removal

## Evidence

Visual screenshots were not captured during this practical exercise. The lab activities and observations were documented based on the exercises performed.

## Conclusion

This lab demonstrated how Windows manages local user accounts and controls access through permissions and security groups.

It also highlighted the importance of limiting administrative privileges and applying the Principle of Least Privilege to reduce security risks.
