### Create and attach a custom security list

Every VCN comes with a default security list. In projects you create your own named or custom security list control network traffic according to our requirements and with only the rules you need and attach it to the subnet instead of the default one.

### Step 1 - Create custom security list

Navigation - Networking -> Virtual cloud networks -> Hub2-VCN -> Security and click Create Security List.

<img width="1513" height="755" alt="image" src="https://github.com/user-attachments/assets/90b3c181-b33b-4f68-a5a0-3721a3493cc1" />


Click Create Security List and provide the required information:

**Name: custom-pub-sl**

**Compartment: Network compartment**

Click on create security list

<img width="1527" height="849" alt="image" src="https://github.com/user-attachments/assets/420ffae3-0700-4d76-9c37-f3094268a31c" />

<img width="1529" height="871" alt="image" src="https://github.com/user-attachments/assets/796f1cc4-f020-45c3-ace5-9c7653f75da0" />


### Step 2 - Add Security List to Subnet
In this add custom security list to public subnet

Navigation Menu → Networking → Virtual Cloud Networks → VCN Name (hub-vcn) → Subnets → Public Subnet → Security → Add Security List

<img width="1523" height="759" alt="image" src="https://github.com/user-attachments/assets/10b6a735-ea47-41af-bf6b-4ac6d6a7bff2" />

In the Add Security List section, select the following:

**Compartment:** Network compartment.

**Security List:** Select custom-pub-sl.

Click on Add Security List

<img width="1524" height="892" alt="image" src="https://github.com/user-attachments/assets/e7b3219d-03ec-4c2a-9784-bbe7a5c8f6da" />
<img width="1515" height="785" alt="image" src="https://github.com/user-attachments/assets/9cab393c-d4c8-4b4b-8c6f-26f58735c010" />


### Step 3 – Create Security Rules

After adding custom Security List with the public subnet, open the custom Security List and add Ingress and Egress Rules.

<img width="1529" height="733" alt="image" src="https://github.com/user-attachments/assets/13f6c2ff-dc2a-490f-8288-28a8a9322480" />
<img width="1509" height="854" alt="image" src="https://github.com/user-attachments/assets/000d3ac6-b2da-43eb-98b8-ab4cb66a3583" />

### Step 4 - Create an Ingress Rule

Add Ingress Rule to permit remote SSH access and incoming ICMP traffic from our specified public IP address.

**Configure the rule with the appropriate values:**

**Source Type:** CIDR

**Source CIDR:** Your Public IP address with /32

**IP Protocol:** TCP

**Destination Port Range:** 22

**Description:** Allow SSH Access from My Public IP

<img width="1527" height="855" alt="image" src="https://github.com/user-attachments/assets/1fba322e-ff4e-473c-b3d0-29c0ea6c1b8d" />

Add 2nd Ingress Rule for ICMP traffic using the following configuration:

**Source Type:** CIDR

**Source CIDR:** Your Instance public subnet with /24

**IP Protocol:** ICMP

**Description:** Allow ICMP Ingress from Instance Public IP
<img width="1516" height="856" alt="image" src="https://github.com/user-attachments/assets/de45c12c-f926-4f83-9034-f35e6350ab52" />


Add 3rd Ingress Rule for TCP traffic using the following configuration:

**Source Type**: CIDR

**Source CIDR:** Your Instance public subnet with /24

**IP Protocol:** TCP

**Description:** Allow SSH Access TCP Ingress from My Instance Public IP

Save the rules after entering the required details.

<img width="1517" height="879" alt="image" src="https://github.com/user-attachments/assets/494ce097-16dd-45fb-95cf-8819a518ccdf" />


### Step 5 - Create an Egress Rule

In this we will add an Egress Rule to permit outgoing traffic.

Configure the rule with the following details:

**Destination Type:** CIDR

**Destination CIDR:** 0.0.0.0/0`

**IP Protocol:** All Protocols

**Description:** Allow all type of outgoing connection

Click Add Egress Rules to save the configuration

<img width="1522" height="864" alt="image" src="https://github.com/user-attachments/assets/7620d601-15b0-4f32-bdcf-44fe54acd7e3" />


