# Linux: Users & Groups

Accounts, sudo, groups and permissions.

← [Linux](README.md)

- [Users](#users)
- [Groups](#groups)

## Users

basic commands

``` bash
sudo su
su username
passwd username
adduser username
deluser username
```
Who is Logged In & who is online
``` bash
whoami
who
w
```

List Users
``` bash
compgen -u
```

``` bash
# All stored user info
cat /etc/passwd
# specific user info
cat /etc/passwd | grep username
```

grant sudo rights
``` bash
sudo usermod -aG sudo username
# user can run docker without sudo
sudo usermod -aG docker username
# -a (Append)
# -G (Groups)
```

```bash
visudo
```

```bash
username ALL=(ALL:ALL) NOPASSWD:ALL
username ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
username ALL=(ALL:ALL) NOPASSWD: /usr/bin/apt, /usr/bin/systemctl
```
Change Age (chage)
```bash
# see the current password expiry status
chage -l username
# set expiration date
chage -E 2026-12-31 username
# "freeze" an account without deleting their files
chage -E 0 username
# Password Never Expires
chage -m 0 -M 99999 -I -1 -E -1 username
# -m minimum days between password change, 0 is anytime
# -M days pass is valid, 99999 is 273 years
# -I inactive days, -1 negative one, disables this lock
# -E expiration date, -1 negative one, never expires
```

passwd
```bash
passwd -S username

# Example Output:
username L 04/30/2026 0 90 7 28
# L (Locked), P (Password set/Usable), or NP (No Password)
# 04/30/2026 Date the password was last updated.
# 0 Days before the user is allowed to change it again.
# 90 (expiry) Days before the password must be changed
# 7 Days before expiry that the user gets a warning
# 28 Days after expiry before the account is disabled.

# Lock user password
passwd -l username
# Unlock user password
passwd -u username
# forces user to change password every 90 days
passwd -x 90 username
# must wait at least 5 days before they can change password
passwd -n 5 username
# warn 7 days before the password expires
passwd -w 7 username
# forces password change on next login
passwd -e

# will refuse to unlock an account that has no password
# if double locked will remove one exclamation point
```

```bash
grep username /etc/shadow
# example outputs:
# ! Locked with passwd -l or usermod -L
username:!$6$somesalt$somehash...:19850:0:90:7:::
#!! Double Locked or created without a password
username:!!:19850:0:90:7:::

# hashing algorithm:
# $1$: MD5 (Ancient, do not use)
# $2a$: Blowfish (bcrypt)
# $5$: SHA-256
# $6$: SHA-512  (user on a fresh ubuntu 24.04 install)
# $y$: Yescrypt (The new Ubuntu default)
```
Failed login 
```bash
faillock --user username
# Clear all failed login records
faillock --user username --reset
```
usermod
```bash
# Lock user
usermod -L username
# Unlock user
usermod -U username

# Fully lock an account (including SSH key access)
usermod -s /sbin/nologin username
# for system service accounts (like www-data or mysql) 
# that need to own files and run processes 
# but should never be used by a human to log in.

# Generate a Hashed password
# Yescrypt
mkpasswd -m yescrypt
# SHA-512 
openssl passwd -6 "yourpasswordhere"
```
---

## Groups

list groups from file
``` bash
cat /etc/group

# list only group names
cut -d: -f1 /etc/group

# list groups created by users
awk -F: '$3 >= 1000 {print $1}' /etc/group
```


get entries, talks to Name Service Switch (NSS)
``` bash
getent group
# list "sudo" users
getent group sudo | cut -d: -f4
```

list groups for user
``` bash
groups username
```


``` bash
groupadd webmasters
# audo assign GID
groupadd -r sysadmins
# -r (--system) Flag
# It chooses a Group ID (GID) from the system range. 
# regular groups usually start at GID 1000. 
# System groups use a lower range (typically 100–999).
groupadd -g 2000 dbadmin
# -g GID --gid
# Forces the group to have a specific ID number.
# for Matching GIDs across multiple servers.
```

```bash
# to view folder group access
getfacl /path/to/folder
# to grant permissions to a specific group
setfacl -m g:group_name:rwx /path/to/folder
# to set default permissions for future files/folders
setfacl -d -m g:group_name:rwx /path/to/folder
# to view folder group access
getfacl /path/to/folder
# to remove a specific group's permissions
setfacl -x g:group_name /path/to/folder
# to remove all ACL permissions from a folder
setfacl -b /path/to/folder
```

---
