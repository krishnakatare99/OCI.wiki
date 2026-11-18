#  Stateless vs Statefull Security List

In Oracle Cloud Infrastructure (OCI), security list rules act as virtual firewalls for subnets and come in two types—stateful and stateless—depending on whether they track connection state. Stateful rules are the default and automatically allow return traffic for permitted connections, while stateless rules evaluate every packet independently and require explicit rules in both directions.

### Stateful Security Rules

**• Connection tracking:** 

Tracks active connections so that if inbound traffic is allowed, the matching outbound response traffic is allowed automatically (and vice versa).

**• Simpler rule setup:**

You only write a rule for the initiating traffic direction (for example, allowing inbound TCP port 22 for SSH) without creating a separate rule for return traffic.
 
**• Use cases:** 

Ideal for general workloads, SSH, database connections, and environments where ease of rule management is a priority.


### Stateless Security Rules

**• No connection tracking:** 

Evaluates each individual packet independently against your ingress and egress rules without tracking session state.

**• Explicit bidirectional rules:** 

Return traffic is not allowed automatically; you must configure explicit rules for both the incoming request and outgoing response (including ephemeral ports when applicable).

**• Performance and overhead:** 

Bypasses connection tracking overhead, making it well-suited for high-volume traffic flows or performance-sensitive scenarios.


<img width="691" height="418" alt="image" src="https://github.com/user-attachments/assets/75bcb99b-f69f-48cb-bc50-84fe8ba3eccd" />





 