**COMPARTMENT**

In OCI, a compartment is a logical container used to organize and manage cloud resources, enabling structured access control and resource isolation for security and administration purposes.

**Definition and Purpose**

A compartment in OCI acts as a logical grouping for cloud resources such as compute instances, databases, storage buckets, and networking components. Compartments are not physical locations or separate accounts; they are a way to segment resources within a single OCI tenancy. By organizing resources into compartments, users can manage access permissions, billing, and security more efficiently.

**Key Features of Compartments**

**Access Control:** Using OCI Identity and Access Management (IAM), you can assign policies to compartments to control which users or groups can create, modify, or delete resources within that compartment. This allows fine-grained security management.

**Hierarchy:** Compartments can be nested, meaning a parent compartment can have multiple child compartments, allowing a hierarchical organization of resources based on projects, teams, departments, or environments (e.g., Development, Testing, Production).

**Isolation:** Resources in separate compartments can be logically isolated, even within the same tenancy, helping prevent accidental access or deployment conflicts.

**Visibility and Billing:** Compartments help in tracking resource usage and costs for different projects or business units, making it easier to analyze spend and allocate costs accurately.

**Practical Use Cases**
A company may create separate compartments for different teams, ensuring that one team cannot inadvertently access or modify another team's resources.
Environments like Development, Staging, and Production can each have their own compartment to control promotions and security policies.
Compartments can be used to segment resources for projects with different compliance requirements or geographic restrictions.

**Important Notes**
The highest-level compartment in OCI is the root compartment, which contains all other compartments and resources. Only administrators typically manage the root compartment directly.

Policies assigned to a parent compartment inherit down to child compartments, but child compartments can also have their own specific policies.
Changing a resource’s compartment requires either moving the resource or recreating it in the new compartment, as not all OCI resources support movement between compartments directly.

In summary, a compartment is a core organizational and security mechanism in OCI that helps companies structure cloud resources, enforce access control, and maintain operational and cost visibility within a tenancy.

# How to create a Compartment in OCI

**Click on the Burger menu/Nevegation menue**


<img width="1532" height="804" alt="compartment 1" src="https://github.com/user-attachments/assets/16517056-6563-4f99-821d-eb0eb87007c8" />


** Click on Identity & Security**

<img width="1530" height="682" alt="compartment 2" src="https://github.com/user-attachments/assets/2b1985e5-8761-408f-9ab1-96915b2c30e0" />

**Click on Compartments**

<img width="1533" height="685" alt="image" src="https://github.com/user-attachments/assets/b51031b9-166a-45a3-9b90-609cb0dd5d1f" />


**Click on the Root Name**

<img width="1518" height="493" alt="image" src="https://github.com/user-attachments/assets/6222df6c-bcc4-4290-ab89-42dec2da6a05" />


**Click on Create Compartments**

<img width="1530" height="762" alt="image" src="https://github.com/user-attachments/assets/e5c6033f-94c4-48de-81e0-75674d8f1338" />

**Write the application name in the Name field and the company details in the Description field and select parent compartment from dropdown menu**

<img width="1529" height="765" alt="image" src="https://github.com/user-attachments/assets/aa3e547f-62df-4a8e-875b-1fd22ed3e0b8" />


**Click on Create Compartment**

<img width="1518" height="771" alt="image" src="https://github.com/user-attachments/assets/6b586cfb-a8e9-4d87-b88c-c7175bd577ef" />


### How to create a Child Compartment for compute and storage under Application Compartment

**Click on Application Compartment**

<img width="1527" height="764" alt="image" src="https://github.com/user-attachments/assets/2aaa78c5-5d6e-402c-a8ac-0157091eacf0" />

**Click on Create Compartment**

<img width="1520" height="766" alt="image" src="https://github.com/user-attachments/assets/e778d396-e882-4321-a590-6996b90186f9" />


### Create child compartment for compute and storage

**Write the compute and storate name in the Name field and the compartment details in the Description field and select parent compartment from dropdown menu**

<img width="1535" height="767" alt="image" src="https://github.com/user-attachments/assets/60e913ee-27ac-4cbf-a035-9906855a4611" />


**Click on Create Compartment**

<img width="1535" height="760" alt="image" src="https://github.com/user-attachments/assets/9c382032-e6ca-4335-866f-476ba2190bcc" />


### Create child compartment for network

**Write the network compartment name in the Name field and the compartment details in the Description field and select parent compartment from dropdown menu**

<img width="1529" height="799" alt="image" src="https://github.com/user-attachments/assets/57d28047-0bd4-41df-8b19-b46f4b813279" />

**Click on Create Compartment**

<img width="1527" height="771" alt="image" src="https://github.com/user-attachments/assets/c4d2288e-289b-40ed-b3aa-826864876f51" />




