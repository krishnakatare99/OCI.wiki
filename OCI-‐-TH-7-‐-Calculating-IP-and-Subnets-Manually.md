# Calculating IP and Subnets Manually 

**Calculating IP-**

Every server needs an IP address to communicate with another server.
IP address is needed in both the conditions whether the communication is internal or public level

**Structure of IP addresses**
IP address is made up of four octets.

Octets are made up of eight Binary numbers. That means combination of 0 and 1.

If you mean how to write an IPv4 address, use 4 octets separated by dots:

Example:
10.0.0.0

<img width="153" height="70" alt="image" src="https://github.com/user-attachments/assets/24fc7290-a836-492c-ba76-e2d0c05cc379" />

Each octet = 8 bits, so the complete IPv4 address = 32 bits.

**Binary place values -**


128  64  32  16  8  4  2  1  

**Sequence of IP address -**

<img width="154" height="382" alt="IP adress sequence" src="https://github.com/user-attachments/assets/6507569e-4096-44f4-b869-3ee51a6dea0a" />


# Calculating Subnets Manually 
**Subnet Masking -**

Freezing the subnet from left to right.

for example

**1. 10.0.0.0/8**

In that we freeze or masking first octet. After masking you cannot edit or change IP for that particular octet.

(10.)0.0.0/8
here we can edit remaining 3 octets from right.

**Calculation -**

<img width="809" height="386" alt="image" src="https://github.com/user-attachments/assets/35740d93-d230-42ec-9f38-002fdaa1408a" />



**2. for 10.0.0.0/16**

you are masking till 2nd subnet from left.

(10.0.)0.0/16 
here we can edit remaining last 2 octets from right.

**Calculation -**

<img width="837" height="393" alt="image" src="https://github.com/user-attachments/assets/c8ebcf21-4535-490f-a808-666d85532348" />


**3. for 10.0.0.0/24**

you are masking till 3rd subnet from left.

(10.0.0.)0/24 
here we can edit remaining last 1 octets from right.

**Calculation -**

<img width="699" height="391" alt="image" src="https://github.com/user-attachments/assets/7f7ddc58-4e51-4b1b-9f2c-85429bfd1147" />


**4. for 10.0.0.0/32**

we will get only 1 IP.

**Calculation -**

<img width="498" height="375" alt="image" src="https://github.com/user-attachments/assets/e3875d6d-02e5-4cda-a71d-e2042b96fb8d" />



