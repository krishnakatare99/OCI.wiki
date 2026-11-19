#  Allowing ICMP in Security list within same subnet(Self ‐Rule) and validate via PING utility

### Step 1 – To connect Both Instances
Firstly, open to putty and login both instances by using combination of their public IP and private key then switch to root

Command - sudo su root 

<img width="1332" height="412" alt="image" src="https://github.com/user-attachments/assets/1e5a4b13-5b9f-47a7-9068-d6f59acf4434" />


### Step 2 – Identify Private IP Addresses

Run following command on both the instances to identify the private IP address

command - hostname -i

Instance 1 - bastion-server
Private IP - 10.0.0.164

Instance 2 - bastion2-server
Private IP - 10.0.0.121

<img width="1329" height="411" alt="image" src="https://github.com/user-attachments/assets/2b8e6c2b-55fe-463d-ab4c-6fdeddd91aca" />

### Step 3 – Run ping command for Connectivity Testing

Initially run ping command without changing security list to check the connection between both instances

Command -

Instance 1 - run  ping 10.0.0.121(private ip of bastion2-server)

Instance 2 - run ping 10.0.0.164(private ip of bastion-server)

Wait a little, then press Ctrl+C.

**Result** - The summary shows 0 received, 100% packet loss: no 
connectivity

<img width="1337" height="419" alt="image" src="https://github.com/user-attachments/assets/6c1a0010-96d9-4e7c-9d6d-427b47cd7ab9" />

The instances cannot communicate using ICMP because the required ICMP Echo Request traffic is not permitted by the existing Security List rules.

### Step 4 - Read the default security list
  Go to Networking → Virtual cloud networks → your hub VCN → Subnets → public subnet, 
open the Default Security List and its Security rules tab.

<img width="1531" height="718" alt="image" src="https://github.com/user-attachments/assets/87a8e830-d867-463b-99e5-5d0602cb85e5" />
<img width="1534" height="389" alt="image" src="https://github.com/user-attachments/assets/50a36c96-7a8b-488d-925f-4df3c97d24a2" />
<img width="1263" height="295" alt="image" src="https://github.com/user-attachments/assets/b019b616-805d-4653-ad19-7e40c2721116" />


### Step 5 - Create the ICMP self-rule

1 - Firstly, delete the two default ICMP type 3 rules using the menu, so list is easy to read

<img width="1529" height="757" alt="image" src="https://github.com/user-attachments/assets/747f8ebf-9d02-4e3a-bc46-564dcfdb9960" />

2-  Click Add Ingress Rules. Keep Stateless off and Source Type = CIDR.

3 - In Source CIDR, enter your public subnet’s own CIDR (for example 10.0.0.0/24). This is the 
self rule: only servers in this subnet are allowed.

4 - Set IP Protocol = ICMP. Leave Type and Code empty to allow all ICMP types (or enter Type 8 to allow only echo requests). There is no port for ICMP.

<img width="1532" height="864" alt="image" src="https://github.com/user-attachments/assets/31662c3a-244a-4c20-9c2c-268bc2042855" />

### Step 6 - Click Add Ingress Rules. The list now shows SSH (TCP 22) and ICMP (all types).

<img width="1526" height="900" alt="image" src="https://github.com/user-attachments/assets/0602db06-ec9f-4c9d-871e-fb805d18d613" />

### Step 7 – Verify Connectivity Between Both Instances

Run the ping commands again on both servers.

Allow the commands to execute for a few seconds and press Ctrl + C to view the ping statistics.

**Result** - Both servers successfully communicate with each other using their private IP addresses.

Ping works both ways: 51 and 48 packets transmitted and received, 0% packet loss

<img width="1323" height="423" alt="image" src="https://github.com/user-attachments/assets/67651509-7c5c-4eb3-8ec7-5fed1e9c1361" />





