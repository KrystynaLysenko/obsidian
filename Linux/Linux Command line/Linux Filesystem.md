Linux follows Filesystem Hierarchy Standard (FHS) (1994). It consists of a singe primary (or root) directory with multiple branching sub-directories. Directories accessible by the user are separated form directories needed by an admin.

## Root Directory (/)
It is a starting point of an entire Linux filesystem hierarchical tree. All files and folders will branch from the room even if they are stored in different places physically.
The root is owned by the root user (admin) and its permissions are tightly controlled to allow only admins to add, remove, or modify files in the root.

## Sub-Directories
![[Pasted image 20240604154346.png]]

Linux has several important sub-directories by default, each with its purpose and permissions. Some are accessible by everyone, while others - only by an admin.

This table provides some details on the purpose of each of the common Linux sub-directories.

|**SUB-DIRECTORY**|**PURPOSE**|
|---|---|
|/bin|common binary executables used by all users|
|/boot|files associated with boot loader|
|/dev|attached devices (usb, cdrom, mouse, keyboard)|
|/etc|configuration files|
|/home|personal directories for each user account|
|/lib|shared system libraries|
|/media|directory for mounting removable devices (floppy drive, cdrom)|
|/mnt|directory for mounting filesystems (nfs, smb)|
|/opt|optional vendor add-on software|
|/proc|virtual filesystem for system processes/resources information|
|/root|home directory for administrator account|
|/run|storage for runtime information|
|/sbin|binary executables used by administrator|
|/srv|data for server services|
|/sys|virtual filesystem for hardware/driver information|
|/tmp|temporary files purged on reboot|
|/usr|utilities and read-only user data/programs|
|/var|variable and log files|