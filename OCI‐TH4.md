# 1. Region

A Region is a geographical location where a cloud provider has one or more data centers.

**Examples:**

Mumbai Region
Singapore Region
London Region

A region is usually chosen based on:

Where your users are located
Data residency requirements
Latency
Disaster recovery requirements

Simple example:

India is a geographic area, and a cloud provider may have a Mumbai Region serving customers in India.

## 2. Availability Domain (AD)

An Availability Domain is a physically separate data center or group of data centers within a Region.

A single Region can have multiple ADs.

**For example:**

Mumbai Region

AD 1
AD 2
AD 3

ADs are designed to be isolated from failures in other ADs.

Simple example:

If AD 1 has a major hardware or power failure, applications running in AD 2 can continue operating.


## 3. Fault Domain (FD)

A Fault Domain is a smaller failure-isolation boundary inside an Availability Domain.

An AD can contain multiple Fault Domains.

**For example:**

Mumbai Region
→ AD 1
→ FD 1
→ FD 2
→ FD 3

Fault Domains help protect against failures such as:

Hardware failure
Rack failure
Power failure
Network equipment failure