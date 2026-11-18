# Create Block Volume with Backup

****Step 1. Select storage option from navigation menu then select block volume****

<img width="1527" height="683" alt="image" src="https://github.com/user-attachments/assets/ec9b57bd-fdbf-4479-b290-3ec26a75b34f" />


**Step 2. Always Select compute and storage compartment for creating block volume then Click on create a block volume**
       **1. Ensure your instance is available in same compute and storage compartment 2. also its mandatory that the server and instance must be in same AD then only you can attach them.**

<img width="1529" height="614" alt="image" src="https://github.com/user-attachments/assets/2fea7138-6863-47c3-8358-f1b906ef0dd8" />


**Step 3. Fill the Name and select compute and storage compartment and before choosing availability domain just check instance is there in same AD.**
        **Scroll down and select custom option and choose volume size as per your need.**

<img width="1517" height="878" alt="image" src="https://github.com/user-attachments/assets/5b2c8de8-0eda-4407-acf0-0ba8540c6b21" />


**Step 4. Scroll down directly to backup policy. You can see three backup policies - Gold, Silver and Bronze.**
        **Bronze - backup of data once in a month Silver - backup of data weekly and monthly basis Gold - backup of data by daily, weekly and monthly basis**
        **Note - If you choose gold then there is no chance to lose data. And selection of policy is totally dependent upon which type of data you have.**
         
<img width="1521" height="531" alt="image" src="https://github.com/user-attachments/assets/c38bf95e-871f-429e-a1e6-f90ebbb4a8eb" />



**Step 5. Select Encrypt using Oracle-managed keys to let Oracle manage your data Encryption and click on create block volume.**

<img width="1512" height="474" alt="image" src="https://github.com/user-attachments/assets/b3290a0d-76ee-40f0-8066-04f3e3cf0672" />


**Step 6. Verify details you have selected for block volume such as AD, Compartment, OCID, size etc.**

<img width="1521" height="813" alt="image" src="https://github.com/user-attachments/assets/5d010235-4d16-4766-ba2c-e2d2dbcc9c04" />


**Step 7. Click on attached instances then you can see no instance attached then click on attach instance**

<img width="1531" height="764" alt="image" src="https://github.com/user-attachments/assets/32945d50-1b11-4545-a890-4f8e23c9faab" />


**Step 8. On attach instance window firstly you have to select attachment type as iSCSI because it's a universal protocol and it can be run with any type of OS, except windows. then select Access type Read/write and instance.**

<img width="1513" height="865" alt="image" src="https://github.com/user-attachments/assets/4135d564-01c4-497d-9a13-7fbb62f25ad9" />


**Step 9. Click on attach**

<img width="1226" height="808" alt="image" src="https://github.com/user-attachments/assets/97a86b47-304d-4a2b-8f61-4ce4ac538e9d" />

**Step 10. On next page you can see attached instance**

<img width="1514" height="769" alt="image" src="https://github.com/user-attachments/assets/c5b2840a-24c6-410c-be8d-8767b341fd21" />


**Step 11. Click on three dots of attached block volume and select iSCSI commands and information option**

<img width="1519" height="781" alt="image" src="https://github.com/user-attachments/assets/64e3cd9c-2e70-4a1c-bc37-2de26bacc735" />


**Step 12. Next page you get commands for connecting and disconnecting block volume**

<img width="1521" height="876" alt="image" src="https://github.com/user-attachments/assets/9d5ee57b-91f8-4f4c-b820-d12359130307" />


# Attach Block Volume to an Instance via PuTTY


**Step 1. Open Putty and run lsblk command to see the list of block volumes in your instance right now.**
**It shows only boot volume does not block volume.**
<img width="641" height="305" alt="image" src="https://github.com/user-attachments/assets/8aab9829-3d06-4e24-b807-e6f83750c7ff" />


**Step 2. To attach block volume, copy the connect command from iSCSI command and information and paste on putty then enter and you see it is successfully attached. **

<img width="1530" height="870" alt="image" src="https://github.com/user-attachments/assets/697db3bd-2355-4cd7-9080-a8ec69d0a1e9" />

<img width="1534" height="211" alt="image" src="https://github.com/user-attachments/assets/5b816437-da70-42cb-a4a5-c3c9fdd87ce7" />


**Step 3. Then again run lsblk command to confirm the block volume is attached or not.**

<img width="616" height="237" alt="image" src="https://github.com/user-attachments/assets/f8767c01-a685-41b2-8271-6b184864e1bf" />


**Step 4. Check block volume is mounted or not so run df -h command to see**
**you can see not mounted yet.**

<img width="863" height="287" alt="image" src="https://github.com/user-attachments/assets/2d982009-0617-4979-ad4e-e79848ebbf48" />


# Mounting Block Volume

### 1. Create Partition

**Step 1.  Format the disk with fdisk /dev/sdb command, and type m for help.**

<img width="772" height="225" alt="image" src="https://github.com/user-attachments/assets/03e96dd8-1ae1-4bba-9993-a05d06ec0091" />

<img width="744" height="848" alt="image" src="https://github.com/user-attachments/assets/83c34315-b8d2-4b04-915c-350ebbb8274f" />
 

**Step 2. Select n option for create partition**

<img width="662" height="801" alt="image" src="https://github.com/user-attachments/assets/2174b4d5-5cd3-4988-86ae-5ffbc2e0e970" />

**Step 3. Select partition type 1. Primary 2. Extended**
        For first time attaching volume so always choose primary
        Then select partition number - always choose default partition when working with Linux, its a rule

<img width="569" height="163" alt="image" src="https://github.com/user-attachments/assets/c1c3edeb-59f6-4c3f-b9d4-c25847b180e2" />

**Step 4. Hit Enter to choose default option and you will see created partition**

<img width="916" height="147" alt="image" src="https://github.com/user-attachments/assets/42524a06-d04d-47e8-93a6-0cec3915631e" />

**step 5. Hit w and enter to save the changes you did to create partition**

<img width="975" height="364" alt="image" src="https://github.com/user-attachments/assets/2f93efe7-14e8-4990-bfac-1dc02dbc2e8b" />


### 2. Create a Physical Volume (PV)

**Step 1. Run command pvcreate /dev/sdb1 to create physical volume**

<img width="628" height="96" alt="image" src="https://github.com/user-attachments/assets/26448040-a288-4f1f-9485-3a9a92a10e86" />

**Step 2. To check created physical volume run command pvdisplay /dev/sdb1**

<img width="717" height="300" alt="image" src="https://github.com/user-attachments/assets/593d84c1-0bda-4d27-add8-40cec8f62936" />


### 3: Create a Volume Group (VG)

** To create Volume group run command vgcreate vg_u01 /dev/sdb1**
 
<img width="678" height="104" alt="image" src="https://github.com/user-attachments/assets/6d1cdd99-877a-4622-9ac0-9f39fc841960" />

**To check created  Volume group run command vgdisplay vg_u01**
<img width="711" height="487" alt="image" src="https://github.com/user-attachments/assets/18ed5864-44b6-4c5b-af22-fbc5d2eea1a4" />

### 4: Create a Logical Volume (LV) 
**To create LV and map it to our Volume Group (VG) using lvcreate -l 12799 -n lv_u01 vg_u01.**

<img width="657" height="73" alt="image" src="https://github.com/user-attachments/assets/82d65ff8-0f2a-4254-8ee8-f1199623034e" />

**To check all the process that we did to mount block volume run command lsblk again **

<img width="605" height="323" alt="image" src="https://github.com/user-attachments/assets/ba95caa4-f0b0-4658-ac76-90f1969eb953" />

### 5 Mapping LV and VG 

**To create Logical volume inside the volume group run command ls -l /dev/mapper/vg_u01-lv_u01**

<img width="874" height="57" alt="image" src="https://github.com/user-attachments/assets/c193d163-8605-435c-b321-202abe75eb56" />

### 6. Formatting and mounting LV in file system in ext4 format
**command used - mkfs.ext4 /dev/mapper/vg_u01-lv_u01**

<img width="919" height="428" alt="image" src="https://github.com/user-attachments/assets/da1dacd2-e6e7-4e58-ae74-956658c8d23c" />

### 7. Mounting folder so will use this folder to save server data
       To use command - mkdir /u01
<img width="408" height="94" alt="image" src="https://github.com/user-attachments/assets/3e3b4808-a912-4ada-973d-f3e03f8f1db4" />

### 8. Mounting Logical volume - vg_u01-lv_u01 to folder u01

command used - mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
to check its mounted use command lsblk

<img width="764" height="316" alt="image" src="https://github.com/user-attachments/assets/a87c7e35-6fb0-42a3-b6ae-aff7dbb0a7a8" />


### 9. Mounting Block Volumes Permanently
 
**To permanently save you have to add lines (/dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2) in fstab file in etc folder**

command used - vi /etc/fstab 

<img width="1327" height="922" alt="image" src="https://github.com/user-attachments/assets/7d0b6c90-74d1-45aa-924d-7112dc32813e" />

**To mount permanently use mount -a command to mount all**

<img width="573" height="299" alt="image" src="https://github.com/user-attachments/assets/5bab185d-9ff5-4958-be9f-fff91c9bf847" />

**To check mounted or not run lsblk and df -h**

<img width="773" height="549" alt="image" src="https://github.com/user-attachments/assets/b30cdcc1-7099-46ec-986b-ec13fbb883d7" />

**Lastly reboot server to save all the changes and check again its mounted or not**

<img width="1193" height="801" alt="image" src="https://github.com/user-attachments/assets/7b81ffe1-bbbf-4865-9b4a-bd2df9ba196d" />

<img width="835" height="591" alt="image" src="https://github.com/user-attachments/assets/1e7d29b9-1ebd-4a52-bd55-84ebb951961b" />













        

