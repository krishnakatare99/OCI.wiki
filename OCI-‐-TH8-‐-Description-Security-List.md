# Security List

A security list is a collection of firewall rules that determine what network traffic can enter (ingress) or leave (egress) instances in an OCI subnet. These rules apply to all VNICs in the subnet, ensuring consistent security behavior across every compute instance.


### Core Components of a Security List

**1. Direction (Ingress or Egress)**

Every rule is either:

Ingress — controls incoming traffic to VNICs.

Egress — controls outgoing traffic from VNICs.

This determines whether the rule applies to packets entering or leaving the subnet or NSG. 


**2. Source / Destination Type**

Depending on direction:

Ingress rule → Source

Egress rule → Destination

Types include:

CIDR block (e.g., 0.0.0.0/0, VCN CIDR)

Service (OCI public services)

Network Security Group (NSG)

CIDR is the most common and defines the IP range allowed. 


**3. Source / Destination CIDR**

Defines the exact IP range from which traffic is allowed (ingress) or to which traffic is allowed (egress).

Examples:

0.0.0.0/0 → allow from/to anywhere

VCN CIDR → allow internal communication

IPv6 CIDR (/0) → allow IPv6 traffic

These CIDRs must be chosen carefully to avoid exposing resources unnecessarily.

**4. Protocol**

Specifies the network protocol:

TCP

UDP

ICMP

ALL (not recommended unless necessary)

Each protocol has its own behavior:

TCP → connection‑oriented (used for SSH, HTTP, HTTPS)

UDP → connectionless (used for DNS, streaming)

ICMP → diagnostic messages (ping, MTU discovery) 


**5. Port Range**

Defines which ports are allowed for the selected protocol.

For TCP/UDP, you specify:

Source port range (usually “All”)

Destination port range (e.g., 22, 80, 443)

Examples:

SSH → TCP 22

HTTP → TCP 80

HTTPS → TCP 443

For ICMP, you specify:

Type (e.g., 3 for fragmentation messages)

Code (e.g., 4 for MTU discovery)


### Default Security List

Every new VCN includes a default security list with basic rules such as:

Allowing SSH (TCP/22) from anywhere

Allowing essential ICMP for troubleshooting

Allowing broad egress traffic

You can modify or replace these rules based on your workload.
