# Create Block Volume with Backup

**Step 1. Select storage option from navigation menu then select block volume**

<img width="1527" height="683" alt="image" src="https://github.com/user-attachments/assets/ec9b57bd-fdbf-4479-b290-3ec26a75b34f" />


Step 2. Always Select compute and storage compartment for creating block volume then Click on create a block volume
       1. Ensure your instance is available in same compute and storage compartment 2. also its mandatory that the server and instance must be in same AD then only you can attach them.

<img width="1529" height="614" alt="image" src="https://github.com/user-attachments/assets/2fea7138-6863-47c3-8358-f1b906ef0dd8" />


Step 3. Fill the Name and select compute and storage compartment and before choosing availability domain just check instance is there in same AD.
        Scroll down and select custom option and choose volume size as per your need.

<img width="1517" height="878" alt="image" src="https://github.com/user-attachments/assets/5b2c8de8-0eda-4407-acf0-0ba8540c6b21" />


Step 4. Scroll down directly to backup policy. You can see three backup policies - Gold, Silver and Bronze.
        Bronze - backup of data once in a month Silver - backup of data weekly and monthly basis Gold - backup of data by daily, weekly and monthly basis
        Note - If you choose gold then there is no chance to lose data. And selection of policy is totally dependent upon which type of data you have.
         
<img width="1521" height="531" alt="image" src="https://github.com/user-attachments/assets/c38bf95e-871f-429e-a1e6-f90ebbb4a8eb" />



Step 5. Select Encrypt using Oracle-managed keys to let Oracle manage your data Encryption and click on create block volume.

<img width="1512" height="474" alt="image" src="https://github.com/user-attachments/assets/b3290a0d-76ee-40f0-8066-04f3e3cf0672" />


Step 6. Verify details you have selected for block volume such as AD, Compartment, OCID, size etc.

<img width="1521" height="813" alt="image" src="https://github.com/user-attachments/assets/5d010235-4d16-4766-ba2c-e2d2dbcc9c04" />


Step 7. Click on attached instances then you can see no instance attached then click on attach instance

<img width="1531" height="764" alt="image" src="https://github.com/user-attachments/assets/32945d50-1b11-4545-a890-4f8e23c9faab" />


Step 8. On attach instance window firstly you have to select attachment type as iSCSI because it's a universal protocol and it can be run with any type of OS, except windows. then select Access type Read/write and instance.

<img width="1513" height="865" alt="image" src="https://github.com/user-attachments/assets/4135d564-01c4-497d-9a13-7fbb62f25ad9" />


Step 9. Click on attach

<img width="1226" height="808" alt="image" src="https://github.com/user-attachments/assets/97a86b47-304d-4a2b-8f61-4ce4ac538e9d" />

Step 10. On next page you can see attached instance

<img width="1514" height="769" alt="image" src="https://github.com/user-attachments/assets/c5b2840a-24c6-410c-be8d-8767b341fd21" />


Step 11. Click on three dots of attached block volume and select iSCSI commands and information option

<img width="1519" height="781" alt="image" src="https://github.com/user-attachments/assets/64e3cd9c-2e70-4a1c-bc37-2de26bacc735" />


Step 12. Next page you get commands for connecting and disconnecting block volume

<img width="1521" height="876" alt="image" src="https://github.com/user-attachments/assets/9d5ee57b-91f8-4f4c-b820-d12359130307" />


# Attach Block Volume to an Instance via PuTTY


Step 1. Open Putty and run lsblk command to see the list of block volumes in your instance right now.
It shows only boot volume does not block volume.
<img width="641" height="305" alt="image" src="https://github.com/user-attachments/assets/8aab9829-3d06-4e24-b807-e6f83750c7ff" />


Step 2. To attach block volume, copy the connect command from iSCSI command and information and paste on putty then enter and you see it is successfully attached. 

<img width="1530" height="870" alt="image" src="https://github.com/user-attachments/assets/697db3bd-2355-4cd7-9080-a8ec69d0a1e9" />

<img width="1534" height="211" alt="image" src="https://github.com/user-attachments/assets/5b816437-da70-42cb-a4a5-c3c9fdd87ce7" />


Step 3. Then again run lsblk command to confirm the block volume is attached or not.

<img width="616" height="237" alt="image" src="https://github.com/user-attachments/assets/f8767c01-a685-41b2-8271-6b184864e1bf" />


Step 4. Check block volume is mounted or not so run df -h command to see
you can see not mounted yet.

<img width="863" height="287" alt="image" src="https://github.com/user-attachments/assets/2d982009-0617-4979-ad4e-e79848ebbf48" />


# Mounting Block Volume

Step 1.  Format the disk with fdisk /dev/sdb command, and type m for help.

<img width="772" height="225" alt="image" src="https://github.com/user-attachments/assets/03e96dd8-1ae1-4bba-9993-a05d06ec0091" />

<img width="744" height="848" alt="image" src="https://github.com/user-attachments/assets/83c34315-b8d2-4b04-915c-350ebbb8274f" />
 

Step 2. Select n option for create partition

<img width="662" height="801" alt="image" src="https://github.com/user-attachments/assets/2174b4d5-5cd3-4988-86ae-5ffbc2e0e970" />

Step 3. Select partition type 1. Primary 2. Extended
        For first time attaching volume so always choose primary
        Then select partition number - always choose default partition when working with Linux, its a rule

<img width="569" height="163" alt="image" src="https://github.com/user-attachments/assets/c1c3edeb-59f6-4c3f-b9d4-c25847b180e2" />



        

