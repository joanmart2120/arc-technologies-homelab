## 1. Reported Issue
- Sarah is a new employee at ARC Technologies who needs access to her workstation. HR has requested that IT create her Windows account and configure the appropriate permissions.
## 2. Troubleshooting
- We opened command prompt and used *net user* to verify that the Sarah has not had an account already created.
![List of Users](../screenshots/ARC-002/01-list-of-users.png)
- Once we have verified Sarah doesn't already have an account, we try to create her username using the naming convention used previously, sjohnson. We ran into a system error that was related to a permissions issue.
![System Error](../screenshots/ARC-002/02-system-error.png)
- After running the cmd as Administrator, we were able to create an account for Sarah using the command *net user sjohnson \* /add* and set a temporary password. We verified the account was present in the list of users.
![Account Created](../screenshots/ARC-002/03-account-created.png)
- After that, we verified that the sjohnson account had the correct permissions. Using *net user* we were looking at the account active status being Yes, Password required being Yes, and in terms of permissions, Local Group Memberships being *Users & Global Group memberships being *None (specifically no Admin privileges).
![Account Created](../screenshots/ARC-002/04-account-info.png)
- As a common practice, we wanted to make sure that Sarah was able to set her own password after using the temp password given to her by IT. We changd the password settings using */logonpasswordchg:yes* to make sure she would have to change the temp password at her next login.
![Temp Password](../screenshots/ARC-002/05-temp-password.png)
- Lastly, we just made sure Sarah was able to login using her new account.
![User Login](../screenshots/ARC-002/06-user-login.png)
## 3. Findings
- Sarah Johnson did not have an existing local Windows account.
- The initial account creation attempt failed with System Error 5 because Command Prompt was not running with elevated administrative privileges.
- Running Command Prompt as an administrator resolved the permissions issue and allowed the account to be created successfully.
- Sarah's account was successfully configured as a standard user with no administrative privileges, requiring her to change her password upon initial login.
- The account was verified through a successful Windows login.
