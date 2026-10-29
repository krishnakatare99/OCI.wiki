# Resizing Block Volumes

**Step 1 - Go to the Storage and select block volume and check previous size of BV and click on edit option.**

<img width="1532" height="945" alt="image" src="https://github.com/user-attachments/assets/5a87a38d-e071-46c2-813e-296945da457d" />


**Step 2 - Fill the size and click on Update **

<img width="1231" height="811" alt="image" src="https://github.com/user-attachments/assets/6e76d9e5-b4b6-440a-be35-6b098894336b" />


**Step 3 - Copy the rescan command from popup window and run this command in putty**
<img width="758" height="474" alt="image" src="https://github.com/user-attachments/assets/ab1fe5bc-074e-427b-8461-06b3864df8ce" />


**Step 4 - login to putty and run lsblk and df -h command and you will see new updated size.**

<img width="634" height="335" alt="image" src="https://github.com/user-attachments/assets/2b00fd5c-9655-4a31-9cd6-8c1773185522" />

**Step 5 - Next will run rescan command with some modification in command **
**There are 2 commands in rescan, so we have to run 1 by 1 command**

**So we create partition in sdb by the use of 2 rescan commands below**

**1st Command - sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1**
**2nd command - echo "1" | sudo tee /sys/class/block/sdb/device/rescan**

<img width="883" height="185" alt="image" src="https://github.com/user-attachments/assets/026c625b-7845-4f61-96da-d90e1df7ffa8" />

Step 6 - To check the block volume size changes by using lsblk
         
<img width="632" height="266" alt="image" src="https://github.com/user-attachments/assets/29237650-c342-45fb-b6ca-71788709eff1" />

Result show the disk size is updated but still partition sdb 1 and logical volume still not increased in size

**Step 7 - Check the Existing Partition Size**
**Run command - sudo parted /dev/sdb print**

<img width="667" height="235" alt="image" src="https://github.com/user-attachments/assets/035e8d80-f2fe-4d19-9f31-2ab8a6ebc8b2" />

**Result still shows no increase in the partition size**

**Step 8 - Increase partition size **
**Run command - sudo growpart /dev/sdb 1**

<img width="1185" height="158" alt="image" src="https://github.com/user-attachments/assets/f31724dc-9cab-42de-b680-1f3813458f41" />

**Result shows - Old size and new increased size**

**Step 9 - To check the size of partition**
**Run command - sudo parted /dev/sdb print**

<img width="705" height="230" alt="image" src="https://github.com/user-attachments/assets/87fee201-46f2-42eb-bfb1-3fbec0ee2c09" />

**Here you can see in above image increased size of partition**

**step 10 - To check increased size of partition and logical volume **
**Run command - lsblk**

<img width="671" height="266" alt="image" src="https://github.com/user-attachments/assets/01798f98-4779-4217-a3c3-ed8f79e87b08" />

Step 11 - To check Logical Volume Information
Run command -  lvdisplay -am /dev/mapper/vg_u01-lv_u01

<img width="923" height="552" alt="image" src="https://github.com/user-attachments/assets/daf3a711-85d6-43e0-8956-2c265cd8ecbd" />

**Result shows - Logical volume size still shows 50 gb**

**Step 12 - Resize the Physical Volume**
**Run command - pvresize /dev/sdb1**

<img width="856" height="103" alt="image" src="https://github.com/user-attachments/assets/b405b2e9-4471-4c74-99d2-3dcc0345cef8" />

**Step 13 - To check Physical Volume Information**
**Command - pvdisplay /dev/sdb1**

<img width="695" height="264" alt="image" src="https://github.com/user-attachments/assets/001aabc8-39dc-4950-b52d-ae781d328380" />

**Result shows increased in Physical volume size but still PE extent (physical Extent) size is same as previous, so it means 50gb is usable right now**

**Step 14 - To check Volume Group Information**
Run command -  vgdisplay vg_u01

<img width="716" height="484" alt="image" src="https://github.com/user-attachments/assets/a495dbec-c6f9-4d96-a248-2003907046b8" />
Result shows - Still logical volume size is not increased still shows 10 gb free space not utilized fully.

**Step 15 - Extend the Logical Volume size**
**Run Command - lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01**

<img width="1270" height="97" alt="image" src="https://github.com/user-attachments/assets/af3de017-081e-4906-94ad-f8999f125492" />

**Step 16 - To Cheak file system run command df -h**

<img width="909" height="308" alt="image" src="https://github.com/user-attachments/assets/217e1c30-93a2-4ffe-97ec-0772afe1cdfa" />
 
**Here above image shows that still directory shows 50gb there is no increase in size but linux system run on file system so we have to resize file system**

**Step 17 - Resize the Filesystem**

**Run command - resize2fs /dev/mapper/vg_u01-lv_u01**

<img width="1019" height="148" alt="image" src="https://github.com/user-attachments/assets/0645a0f6-c28a-4b9e-a3b7-7041384d2149" />

**Run command - df -h to check increased file system size**

<img width="853" height="312" alt="image" src="https://github.com/user-attachments/assets/42cfa74b-aa67-4922-8e07-247339cd66ae" />
 **Now result shows 60gb in size**

**Step 18 - To check final size of the block volume by using lsblk**

<img width="628" height="261" alt="image" src="https://github.com/user-attachments/assets/2a3b62bf-90a7-4227-8536-ec7ec020af0c" />




