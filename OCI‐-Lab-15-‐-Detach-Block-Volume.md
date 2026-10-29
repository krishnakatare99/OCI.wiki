# Detach Block Volume

****Step 1 - Check disc and filesystem Information before detaching block volume****
**Command - lsblk**

<img width="625" height="279" alt="image" src="https://github.com/user-attachments/assets/279d7ea7-e9fc-41cf-bcc3-75df00044ce3" />

**Result - we can see disc size, partition size and logical volume size**

**Step 2 - Adding test file in u01 folder and mount it to u01**

**command - du -sh /u**
<img width="455" height="97" alt="image" src="https://github.com/user-attachments/assets/73ae1113-7611-4749-bf0b-be79c6b3f49a" />

**Command - df -h**
<img width="837" height="292" alt="image" src="https://github.com/user-attachments/assets/ccf04c55-334c-4330-8b7f-9030682072aa" />


**Step 3 - Unmount logical volume from folder u01**
**command - umount /u01**
**To check unmounted or not run command lsbl and df -h**

<img width="888" height="504" alt="image" src="https://github.com/user-attachments/assets/ec83e900-cc36-421f-a518-95797322a022" />

**Result - In command lsblk it still showing block volume but in df -h command result shows it is removed that means it unmounted from folder u01**

**Step 4 - Copy the disconnect command from console and run in putty**
         **Pathway - Compute - instances - click on running server - storage - block volume - iSCSI command ^ information - copy disconnect command**

<img width="1495" height="869" alt="image" src="https://github.com/user-attachments/assets/ee35c215-4a0b-4520-8bae-159836e78e7d" />
<img width="1228" height="839" alt="image" src="https://github.com/user-attachments/assets/3749d27d-7cfd-45d2-b884-3d45a3f35d3e" />

<img width="898" height="198" alt="image" src="https://github.com/user-attachments/assets/4ab3a28c-8399-4c7b-aa31-93632c041bd2" />

**Step 5 - Again run lsblk command to verify that it is removed from block volume**
**Command - lsblk**

<img width="610" height="186" alt="image" src="https://github.com/user-attachments/assets/04f110c1-10e5-456a-870c-2431a05fc625" />

**Step 5 - Remove the associated line with block volume from fstab **

**Command - vi /etc/fstab**

<img width="1536" height="1024" alt="Screenshot (7)" src="https://github.com/user-attachments/assets/174b88e1-3510-444f-a731-d175ac1d3db3" />

**Result - Successfully detach block volume from server in putty**

**Step 6 - Detach block volume from console**
**pathway - go to attached block volume - click on three dots - click on detach**

<img width="1536" height="1024" alt="Screenshot (8)" src="https://github.com/user-attachments/assets/d7cbddee-410c-4ae3-b576-ee2f327ff3c3" />
<img width="1536" height="1024" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/9f04eab6-caba-46b3-8606-af410ab8096d" />

<img width="1536" height="1024" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/3977cd92-802b-4ab8-9ce9-fd0967c4f830" />




