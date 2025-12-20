Linux supports multiple users on the same system. There are different tiers of users, including *admin*, that can make changes on other users and file permissions.

## Objectives:
- Classification of Linux users
- Users and groups
- File permissions
- Modifying users, groups, and permissions
- Admin-related commands
## ==Classification of Linux Users==
### Admin or superuser
A Linux user can be either admin or non-admin. Admin has full control over the entire system. Non-administrator has little of no access to certain `system/configuration` files.
### Non-admin
Can be either **normal** user or **system** user.
#### Normal user
Normal users are *real people*. An individual user is given a user account, and limited access to comp applications, files, and resources.

#### System user
It is a *non-human* or computer-generated account. They are created to run a specific program or process, such as a **web server**, or **backup** program. This type has *limited control* and are designed to have only enough access to manage a particular process.

## ==Users and Groups in Linux==
*All users* on Linux have a name and a **unique user identification (UID)**, **group** and **group identification (GID)**.
They are assigned *based on the type of the user*.
- Administrator (root): `UID` and `GID` = `0`
- System user (computer generated): `UID` and `GID` from `1` to `999`
- Normal user (real people): `UID` and `GID` = `1000` or greater, incremented for every user

When the user is created, they are *by default assigned a matching GUI*, so they end up having their own group. We can also *create groups* of our own and add users to them. Users can be a part of **more than 1 group**.

Admin users *can also view and modify* the user and group information stored in the read-only **/etc/passwd** and **/etc/group** files.

In Linux, *everything is based on permissions*. Each file or directory has an owner, and a group (or groups), that *has more permission*s to read, write or execute, than users, who is not the owner, or who doesn't belong to those groups. **Group can also be an owner**.

![[Pasted image 20240609211247.png]]
Let's break down the permissions line for `file-1.txt`:
- the first char identifies the resource, as a directory `d` or a file `-`.
- `rw-`: for the file owner
- `rw`: for the group(s) that have permission the file
- `r--`: for other users

What these symbols mean:
- `r`: 'read' - contents can be viewed, but not edited, renamed, added or deleted.
- `w`: 'write' -  contents can be viewed, edited, renamed, added and deleted.
- `x`: 'execute' - contents can be ran as a `program` or a `script`.
- `-` = permissions don't apply

Read-write-execute permissions can also be written as numbers, with each being a power of two. Each set of triplets can be expressed as the sum of the permissions that apply.

| PERMISSION | NUMBER | LETTER |
| ---------- | ------ | ------ |
| read       | 4      | r      |
| write      | 2      | w      |
| execute    | 1      | x      |
We can change permissions with `chmod` command.

### Elevating Privileges (`sudo`)
`sudo` command *temporarily* evaluates a user to a one, that is a member of the **admin group**.
### Adding and Modifying Users and Groups

As an administrator, there are commands at your disposal to add, delete, or modify users and groups:
- `useradd` creates a new user
- `groupadd` creates a new group
- `usermod` and `groupmod` can be used to modify users and groups
- `userdel` and `groupdel` can be used to delete users and groups.
- `chown` and `chgrp` allow the superuser/admin to change who owns the resource, file, or directory while `chmod` changes the read-write-execute permission levels. *==Note==*: We need to be the owner of the file or admin to use `chmod`
Permissions can also be modified thru *GUI*.