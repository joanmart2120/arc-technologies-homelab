## 1. Reported Issue
Michael Torres reported that Windows requests administrator credentials when he attempts to install software or make administrative changes.
The employee can sign in and use the computer normally but cannot perform tasks requiring elevated permissions.

## 2. Troubleshooting
- Signed into the workstation using Michael Torres' account.
- Confirmed the employee could access Task Manager & Command Prompt.
- Attempted to launch both using "Run as administrator."
- Observed Windows requested administrator credentials.
![Standard User Account](../screenshots/ARC-001/01-standard-user-account.png)
- Confirmed the behavior was consistent with a standard user account.

## 3. Findings
- Account is functioning as normal
- Michael's account uses standard-user permissions instead of administrator privileges
- Identified software Michael is attempting to install and performed approved installation using admin credentials
![Software Installation](../screenshots/ARC-001/02-software-installation.png)
- Ensured Michael is able to use software while signed in
![Software Running](../screenshots/ARC-001/03-software-running.png)
