# CIDR and IP Subnetting with MXToolbox
CIDR (Classless Inter-Domain Routing) and IP subnetting are methods for efficiently organizing and managing IP addresses, and MXToolbox can help analyze and validate these networks.

**What is CIDR?**

CIDR stands for Classless Inter-Domain Routing. It is a method for allocating IP addresses and IP routing that replaces the older system based on fixed classes (A, B, C). CIDR uses the format IP_address/prefix_length, for example, 192.168.1.0/24. Here:

* 192.168.1.0 is the network address

* /24 indicates that the first 24 bits are the network portion, and the remaining bits are available for host addresses

CIDR allows more flexible and efficient allocation of IP addresses, helping to avoid wastage and supporting route aggregation for simpler routing tables.


### What is IP Subnetting?
IP subnetting is the process of dividing a larger IP network (defined by CIDR) into smaller subnetworks. Subnetting involves:

**Network Mask:** Defines how many bits are used for the network versus host portion (for /24, the mask is 255.255.255.0).

**Subnet Addresses:** Each subnet has a unique range of IPs. For example, a /24 network 192.168.1.0/24 can be split into two /25 subnets (192.168.1.0/25 and 192.168.1.128/25).

**Hosts per Subnet:** Calculated as 2^(host_bits) - 2 (subtracting network and broadcast addresses). For a /25, there are 128 total addresses, 126 usable for hosts.

Subnetting improves network management, security, and performance by organizing networks into smaller segments.

**Key Points to Remember**
* CIDR notation simplifies addressing and routing across the internet.

* Subnetting divides a network into smaller, manageable pieces with controlled host counts.

* MXToolbox assists by validating IP addresses, subnets, DNS, and MX records, making it easier to troubleshoot network issues related to specific CIDR blocks.

By understanding CIDR and subnetting, network administrators can optimize IP allocation, improve network organization, and ensure seamless communication across subnets.


##  IP Subnetting with MXToolbox
1. Open MXToolbox

<img width="1524" height="739" alt="image" src="https://github.com/user-attachments/assets/30616ac6-022a-4e11-a215-bd5e4538175a" />


2. Choose and enter an RFC 1918 any Private IP example- 10.0.0.0

<img width="1530" height="652" alt="image" src="https://github.com/user-attachments/assets/ab96b4d3-8581-4587-9605-d249e9215027" />


3. Click on dropdown to select the no of IPs that you need like for ex I choose 64 IPS

<img width="1531" height="862" alt="image" src="https://github.com/user-attachments/assets/03fdb2a3-eaf8-4472-bd6a-77695e18963e" />


