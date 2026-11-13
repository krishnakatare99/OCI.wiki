# ICMP protocol (Internet Control Message Protocol)

ICMP (Internet Control Message Protocol) is a network-layer protocol used by routers and hosts to send error reports, diagnostic information, and operational messages across IP networks. It works alongside IPv4 and IPv6 and powers tools like ping and traceroute, making it essential for troubleshooting connectivity issues.

**What ICMP Is and Why It Exists**

ICMP was created because IP itself has no built‑in error reporting or diagnostic mechanism. When routers or hosts encounter problems—such as congestion, unreachable destinations, or malformed packets—they use ICMP to notify the sender. This makes ICMP essential for network troubleshooting, path discovery, and feedback about network conditions.

**What ICMP Does**

**Error Reporting:** 

ICMP notifies the sender when packets cannot be delivered due to issues like unreachable hosts, TTL expiration, or fragmentation problems. 


**Diagnostics:** 

Tools such as ping (echo request/reply) and traceroute (time exceeded messages) rely on ICMP to measure connectivity and path latency. 


**Network Management:** 

Routers may send ICMP messages to suggest better routing paths or indicate congestion.

**Diagnostic Tools Powered by ICMP**

**Ping**

Sends Echo Request and receives Echo Reply.

Measures round‑trip time, packet loss, and reachability. 
[GeeksForGeeks](https://www.geeksforgeeks.org/computer-networks/internet-control-message-protocol-icmp/)
GeeksForGeeks

**Traceroute**

Sends packets with increasing TTL values.

Routers return Time Exceeded messages, revealing each hop.