# Check connectivity with telnet (port 22)

**Introduction**

Telnet is a network protocol used to establish a remote connection to a device or server over TCP. It allows users to test port reachability and troubleshoot network connectivity issues by verifying if a specific port on a target server is open and reachable.

In this lab, we will use Telnet to verify the port reachability between two compute instances in the same subnet in Oracle Cloud Infrastructure (OCI). The goal is to confirm whether the required port on one instance is open and accessible from the other instance. 

### Step - 1 Find the Private IP Addresses

Firstly, connect to both compute instances using PuTTY.

Execute the following command to identify the private IP address of each instance:

Command - hostname -i

Run above command on both the instances and note down its private IP address.

1. Private IP address - bastion-server
10.0.0.228

2. Private IP address - bastion2-server
10.0.0.101

<img width="1323" height="420" alt="image" src="https://github.com/user-attachments/assets/2b27330f-20b7-4c68-9cc8-ececfa59e8fc" />
Note down both private IP addresses. We will use these addresses during the Telnet connectivity test.

### Step - 2 Configure the OCI Security List

Before testing Telnet connectivity, ensure that the Security List permits TCP communication through port 22.

Navigation - 

Navigation Menu > Networking > Virtual Cloud Networks > hub-vcn > Security Lists

<img width="1258" height="763" alt="image" src="https://github.com/user-attachments/assets/83d4f569-65b6-461a-8707-23a3ca022942" />
Alternatively, open the Security section of the public subnet.

### Step 3- Configure the TCP Ingress Rule

To allow Telnet connectivity to the destination instance, the Security List must contain an appropriate TCP Ingress Rule.

Configure the rule with the following parameters -

Source Type - CIDR

Source CIDR - 10.0.0.0/24
 
IP Protocol - TCP

Destination Port Range - 22

Description - Allow TCP port 22

This rule permits incoming TCP connections on port 22 from instances within the specified subnet.

<img width="1526" height="845" alt="image" src="https://github.com/user-attachments/assets/918e55c6-7357-48cd-9f4e-5ee004bbbb39" />


### Step 4- Configure the TCP Egress Rule

An Egress Rule controls outgoing traffic from the subnet.

Configure the rule with the following parameters -

Source Type - CIDR

Source CIDR - 10.0.0.0/24
 
IP Protocol - TCP

Destination Port Range - 22

Description - Allow TCP port 22 outbound

<img width="1531" height="879" alt="image" src="https://github.com/user-attachments/assets/a513344e-c018-438a-9a68-c9d808ff3a5e" />


### Step 5- Install the Telnet Application

In Root access use command - yum install telnet

yum install telnet

For user access use

sudo yum install telnet

<img width="1491" height="983" alt="image" src="https://github.com/user-attachments/assets/7cb590b2-68c3-4dee-a4ba-532454de8309" />


### Step 6- Test Connectivity Using Telnet

Now that we have identified the private IP addresses, configured the Security List and installed Telnet, we can perform the connectivity test.

<img width="1332" height="419" alt="image" src="https://github.com/user-attachments/assets/f6e61beb-c609-433c-81b2-9523fef0f41f" />



## Test Connectivity: Instance 1 (bastion-server) to Instance 2 (bastion2-server)

First, connect to Instance 1 using PuTTY.

**Instance 1 Details:**

Private IP: 10.0.0.228

Destination Instance: 10.0.0.101

Destination Port: 22

Execute:
telnet 10.0.0.166 22


**Result - **

**Successful Connection**

The actual output received during the lab execution was:

Trying 10.0.0.101...
Connected to 10.0.0.101.
Escape character is '^]'.
SSH-2.0-OpenSSH_9.9

The TCP connection from Instance 1 to Instance 2 was successfully established.

The SSH identification banner indicates that the destination SSH service responded to the connection.


### Test Connectivity: Instance 2 (bastion2-server) to Instance 1 (bastion1-server)

First, connect to Instance 2 using PuTTY.

**Instance 2 Details:**

Private IP: 10.0.0.101

Destination Instance: 10.0.0.228

Destination Port: 22

Execute:
telnet 10.0.0.228 22

**Result - **

**Successful Connection**

The actual output received during the lab execution was:

Trying 10.0.0.228...
Connected to 10.0.0.228.
Escape character is '^]'.
SSH-2.0-OpenSSH_9.9

The TCP connection from Instance 2 to Instance 1 was successfully established.

Both instances can communicate with each other over TCP port 22.




