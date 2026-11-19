# Allowing TCP in Security list

The default security list allows SSH (TCP 22) from 0.0.0.0/0, so anyone on the internet can try to log
in. Replace it with a rule that allows only your own public IP.

### Step 1 – Remove the Existing TCP Ingress Rule
Navigation - Navigation menu > Networking > Virtual cloud networks > hub-vcn > security > Default security list for hub_vcn > security rule

Click on 3 dots on TCP rule then select remove option

<img width="1533" height="881" alt="image" src="https://github.com/user-attachments/assets/6a345e1c-a978-4c63-985a-f73b98f8267f" />

### Step 2 – Check SSH Connectivity after removing the rule

Open putty and login instance by using public IP combination with private key
Select protocal SSH and port 22

Result - Shows no connectivity found. SSH connectivity should fail because the Security List no longer permits incoming TCP traffic on Port 22 from your IP address.

<img width="657" height="414" alt="image" src="https://github.com/user-attachments/assets/fec8f295-d83a-4396-9203-1e8b1aeb783c" />


### Step 3 – Find out Your Public IP Address

Fisrly go to [What Is My IP Address](https://whatismyipaddress.com/). Then copy your IPv4 address.

IPv4: [122.167.118.5](https://whatismyipaddress.com/ip/122.167.118.5)

<img width="1534" height="777" alt="image" src="https://github.com/user-attachments/assets/e538b592-d3f9-4c73-ba4c-52ad3e315898" />

### Step 4 - Create a TCP Ingress Rule for Your Public IP

**Going to default security list then go to security rule and click on add ingress rule**

<img width="1535" height="630" alt="image" src="https://github.com/user-attachments/assets/cfb3b0e2-c005-430a-bf98-a8f20779dd28" />

**Create new security ingress rule By using follwing configurations **

Source type - CIDR

Source CIDR - 122.167.118.5/32

IP Protocol - TCP

destination port range - 22

Click add ingress rule

<img width="1522" height="875" alt="image" src="https://github.com/user-attachments/assets/22ec0734-a04b-4e2c-88e2-458587911318" />

### Step 5 – Check SSH Connectivity

After adding new ingress rule for SSH connectivity, again login instance via putty and check connectivity

Result - SSH Connection successful

<img width="662" height="416" alt="image" src="https://github.com/user-attachments/assets/ce5e55c5-132f-4d0d-b16e-e5abf3d019fb" />










