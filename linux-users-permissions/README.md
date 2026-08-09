# Linux Users and Permissions Lab

## Objective
Practice Linux user management, file permissions, and access control by creating a secondary user and protecting a sensitive file from unauthorized access.

## Environment
- Ubuntu Linux
- Windows Subsystem for Linux (WSL)
- Bash terminal

## Commands Used

### Identify Current User
whoami

### View User Groups
groups

### Create a New User
sudo adduser labuser

### Verify the User
id labuser

### Create Sensitive Test Data
echo "PRIVATE SECURITY DATA" > private.txt

### Restrict File Permissions
chmod 600 private.txt

### Verify Permissions
ls -l private.txt

### Switch Users
su - labuser

### Verify New User
whoami

### Test Unauthorized Access
cat /home/trell/cyber-lab/linux-users-permissions/private.txt

Result:
Permission denied

## What chmod 600 Means

The permission setting `600` gives:

- Owner: read and write
- Group: no permissions
- Others: no permissions

This follows the principle of least privilege by limiting access to only the account that requires it.

## Security Test

After securing the file, I switched from my primary Linux account to a separate test account named `labuser`.

When `labuser` attempted to read the protected file, Linux returned:

Permission denied

This confirmed that the file permissions successfully prevented unauthorized access.

## What I Learned

In this lab, I learned how Linux user accounts and file permissions work together to control access to sensitive information.

I practiced creating users, inspecting account information, changing file permissions, switching between users, and testing whether access controls were properly enforced.

## Skills Practiced

- Linux command line
- Linux user management
- File permissions
- Access control
- Principle of least privilege
- Security testing
