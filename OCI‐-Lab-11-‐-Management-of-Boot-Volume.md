# Management of Boot Volume

**Boot Volume** 

In Oracle Cloud Infrastructure (OCI), a boot volume is a block storage volume that contains the operating system and boot information required to start a compute instance.
When you create an OCI Compute instance, OCI normally creates and attaches a boot volume automatically from the selected OS image.


* In Oracle Cloud Infrastructure (OCI), boot volume management involves managing the storage that contains the operating system and boot files of a Compute instance. 

* Administrators can create, resize, back up, restore, clone, attach, detach, monitor, and delete boot volumes as required. 

* Boot volume backups help protect the operating system and enable recovery in case of failure, while cloning can be used to create duplicate systems for testing or deployment. 

* Boot volumes can also be resized to increase storage capacity, although the partition and filesystem may need to be extended inside the operating system. 

* Proper boot volume management helps ensure system availability, data protection, performance, and easy recovery of OCI Compute instances.


# Linux File System


**1. /(root)** -

The / (root) directory is the top-level directory in the Linux file system. All other directories and files are organized under /.
Think of / as the main folder or starting point of the entire Linux system.

<img width="803" height="636" alt="image" src="https://github.com/user-attachments/assets/f6daf417-7f82-40f1-ab84-5475453059ee" />



**2. /bin -**

The /bin (binary) directory contains essential executable programs or commands needed by users and the Linux system.

In simple words: /bin contains the basic commands needed to work with Linux.

* ls – List files and directories
* cp – Copy files
* mv – Move or rename files
* rm – Remove files
* cat – Display file contents
* mkdir – Create directories


**3. /boot**

The /boot directory contains the important files required to start (boot) the Linux operating system.

It usually contains:
- Linux kernel – The core of the operating system.
- GRUB bootloader files – Help the system load Linux during startup.
- Initial RAM filesystem (initramfs) – Contains files needed during the early boot process.
- Boot configuration files – Help control how Linux starts.

In simple words: /boot contains the files needed to start Linux.


**4. /dev -**
The /dev (devices) directory contains special files that represent hardware devices and virtual devices connected to or used by the Linux system.

For Example -

* Hard disc
* Printer
* CD
* Speaker

In simple words: /dev provides a way for Linux to communicate with hardware devices using files.

<img width="762" height="570" alt="image" src="https://github.com/user-attachments/assets/56a601fc-e148-4ed9-81f8-dfef3ce8650e" />


**5. /etc - **

The /etc directory contains configuration files used by the Linux operating system and installed applications.

In simple words: /etc stores the settings and configuration files that control how Linux and its services work.

<img width="1201" height="611" alt="image" src="https://github.com/user-attachments/assets/a59cc0d2-152e-443d-87a1-ebbb5389d5f5" />


**6. /home - **

In this particular folder, all the users can create their files and directories.

In simple words: /home is where normal users keep their personal files and settings.

<img width="727" height="408" alt="image" src="https://github.com/user-attachments/assets/6a356bb1-d11c-464a-bd02-821389ba6ebd" />


**7. /lib -**

The /lib (library) directory contains important, shared libraries and kernel-related files required by Linux programs and the system.

In simple words: /lib contains the libraries and supporting files required for programs and the Linux system to work.

**8. /media -**

The /media directory is used as a mount point for removable storage devices such as USB drives, CDs, DVDs, and external disks.

When you connect a removable device, Linux may automatically create a directory under /media and mount the device there.


**9. /mnt - Mount**

The /mnt (mount) directory is a standard location used to temporarily mount file systems and storage devices.

In simple words: /mnt is a temporary place where administrators attach or access another file system.


**10. /root -**

The /root directory is the home directory of the root users (administrator) user in Linux.

This is only used by admins and having access.



**11. /run - Run Time Data**

The /run directory stores temporary runtime information created by Linux and running services after the system starts.

It may contain:
- Process IDs (PID) of running services
- Unix sockets used for communication between processes
- Lock files
- Service/runtime information
- Other temporary information needed while the system is running

The contents of /run are generally stored in RAM (tmpfs), so they are normally cleared when the system is rebooted.

In simple words: /run contains temporary information about programs and services that are currently running.


**12. /sbin -**

The /sbin (system binary) directory contains system administration commands that are mainly used by the root user or system administrators.

For example -

* reboot command – Restart the system
* shutdown – Shut down the system
* mount – Mount a file system


**13. /srv -**

The /srv (service) directory is used to store data provided by services running on the Linux system.

For example, if a Linux server is hosting a website, FTP service, or other network service, its service-related data may be stored under /srv.

Example - 
* www - website-files
* ftp - shared-files


**14. /tmp -**

In Linux, /tmp is a directory used for temporary files created by applications, users, and system processes.

Key points
- Location: /tmp
- Purpose: Store temporary data that is only needed for a short time.
- Usually writable by: All users, with special permissions.

What happens to /tmp after reboot?

This depends on the Linux distribution and configuration. On many modern Linux systems, /tmp is backed by tmpfs (RAM) or is cleaned automatically during boot. Therefore, you should not rely on files in /tmp surviving a reboot.


**15. /usr -**

/usr contains user-space programs, libraries, documentation, and other read-only data used by the system.

In /usr there are some directories -

1. /usr/bin -
   It contains executable programs and commands available to users.

   ex - ls
cp
mv
grep
cat
vim
python3
gcc
ssh
git

2. /usr/sbin -

/usr/sbin traditionally contains system administration commands.


3. /usr/lib
/usr/lib contains libraries and supporting files used by programs.




**16. /var -**

/var is one of the major directories in Linux. The name var means "variable" because it stores data that changes frequently while the system is running.

A simple way to remember it:

/usr → software and relatively static data

/var → changing data generated by the system and applications


**17. /proc -**

/proc is a virtual filesystem in Linux that provides information about the running kernel, processes, memory, CPU, and other system resources.