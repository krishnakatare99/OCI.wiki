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

Result - The summary shows 0 received, 100% packet loss: no 
connectivity

<img width="1337" height="419" alt="image" src="https://github.com/user-attachments/assets/6c1a0010-96d9-4e7c-9d6d-427b47cd7ab9" />



