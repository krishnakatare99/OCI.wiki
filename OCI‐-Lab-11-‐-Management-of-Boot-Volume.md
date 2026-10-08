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

In Linux file system, all the directories and files are under the /Root and there is no hierarchy.

**1. /(root)** -

The / (root) directory is the top-level directory in the Linux file system. All other directories and files are organized under /.
Think of / as the main folder or starting point of the entire Linux system.
