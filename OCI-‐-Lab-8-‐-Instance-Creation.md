# Instance Creation
An Instance in Oracle Cloud Infrastructure (OCI) is a compute resource that provides CPU, memory, networking, and storage to run applications and workloads.

In simple words:

An OCI instance is a cloud computer that runs inside Oracle Cloud.

It can be a Virtual Machine (VM) or a Bare Metal server.

**When you create an instance, you typically choose:**

Image → Operating system, such as Oracle Linux, Ubuntu, or Windows

Shape → CPU and memory configuration

VCN/Subnet → Network where the instance will reside

Boot volume → Disk containing the operating system

SSH key → Used to securely connect to a Linux instance

IP address → Used for network communication

# Steps to create Instance

**Step 1 - Click on the Burger menu/Nevegation menu**

<img width="1532" height="804" alt="compartment 1" src="https://github.com/user-attachments/assets/2990e8ec-35d4-4a7c-9626-965c1ad5e51d" />


Step 2 - Click on Compute and then Instances
   
<img width="1451" height="688" alt="image" src="https://github.com/user-attachments/assets/79c33996-ab0f-45e4-9210-cede43c09894" />


Step 3 - Select the correct compartment to create an Instance

<img width="1525" height="783" alt="image" src="https://github.com/user-attachments/assets/34a61cd7-54d2-434d-8f7e-ee6994c97d5f" />


Step 4 - Click on Create instance

<img width="1525" height="747" alt="image" src="https://github.com/user-attachments/assets/497fd904-f0c7-442e-9a16-3385db32e7c8" />


Step 5 - Fill the details like give the instance a name and select the compute service compartment

<img width="1527" height="467" alt="image" src="https://github.com/user-attachments/assets/13e60e9e-943f-42a9-a44e-0bcbd2275a43" />


Step 6 - In the Placement section, choose any one availability domain

<img width="1526" height="834" alt="image" src="https://github.com/user-attachments/assets/e77c4f59-45e0-41db-a730-a6288cfecdc2" />


Step 7 - Click on Advanced options and select the capacity type as per your requirement

<img width="1526" height="901" alt="image" src="https://github.com/user-attachments/assets/9c3d8403-0d46-405d-a282-6585193e9b42" />


Step 8 - Select a Fault Domain or OCI choose by default
<img width="1530" height="932" alt="image" src="https://github.com/user-attachments/assets/c2db1305-9693-4b25-81f9-6f1a59ee7748" />


Step 9 - Click Change image icon
<img width="1523" height="947" alt="image" src="https://github.com/user-attachments/assets/4e69ae2d-b8c7-4099-8839-7b904ea189b7" />


Step 10 - On the image page, select OS and its version - Always prefer to select 2nd latest version
<img width="1246" height="811" alt="image" src="https://github.com/user-attachments/assets/d29202f1-78d3-425a-a868-1db8a51ff3b5" />

<img width="1236" height="872" alt="image" src="https://github.com/user-attachments/assets/f61256e4-e633-41bb-bd59-44842f12a1e1" />

Step 11 - Click Change shape
<img width="1527" height="1016" alt="image" src="https://github.com/user-attachments/assets/882a812f-854b-4f2b-a600-1d400a520604" />


Step 12 - On Browse all shapes page select Instance type and Shape series
<img width="1262" height="789" alt="image" src="https://github.com/user-attachments/assets/90a967d0-0439-42b0-8b56-bb48fb90475d" />


Step 13 - Configure hardware resources and Click Expand button
<img width="1166" height="193" alt="image" src="https://github.com/user-attachments/assets/750e59eb-607c-4c88-9eb9-aa7fbfaf9e30" />


Step 14 - Select the Number of OCPUs and Amount of memory and click Select shape
<img width="1220" height="697" alt="image" src="https://github.com/user-attachments/assets/bf81c049-a165-4ba3-92cb-028f157fe720" />


Step 15 - On the Networking page, under Primary network, choose Select existing virtual cloud network and inside the Virtual cloud network compartment, select the network service compartment. It will automatically select the VCN from that network service compartment

<img width="1527" height="442" alt="image" src="https://github.com/user-attachments/assets/4063df3b-23c6-4376-a899-c45ebac64d6a" />



Step 16 - For Subnet selection, select the network service compartment for the Subnet compartment and then in the Subnet selection dropdown, select Public subnet

<img width="1535" height="347" alt="image" src="https://github.com/user-attachments/assets/b2dfafa1-1ce6-49a3-83a5-f164903c713c" />


Step 17- Inside Private IPv4 address assignment and Private IPv4 address assignment select Automatically assign
<img width="1528" height="771" alt="image" src="https://github.com/user-attachments/assets/58995992-4c6e-4edf-8822-5bfc4f4c418d" />


Step 18 - Add SSH keys, select "Generate a key pair for me" option and download both the Private as well as public keys and click on Next
          On storage page do not select any option and click on next

<img width="1521" height="847" alt="image" src="https://github.com/user-attachments/assets/81ba7823-33b6-4e37-9358-02f0e475cde9" />


Step 22 - Review all the details and click On Create

<img width="1528" height="780" alt="image" src="https://github.com/user-attachments/assets/dcdd4eda-341b-4b2e-8942-7c444905ab04" />

<img width="1531" height="758" alt="image" src="https://github.com/user-attachments/assets/3280c0eb-53df-49c0-a346-e516aa26a26d" />


