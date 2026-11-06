# Tags

OCI tags are structured or free‑form key–value metadata that help you organize, govern, automate, and track cloud resources across your Oracle Cloud Infrastructure tenancy. They enable cost tracking, ownership identification, environment classification, and policy enforcement, making them essential for large-scale OCI operations.

## Basic Tagging Concepts

**Tag namespace**

Tag namespace is a container of tag keys. It consists of zero or more tag key definitions and must be unique across the tenancy.

**Tag Key**

Tag Key is the name used for the tag. Tag keys for defined tags must be created in a namespace.

**Tag Value Type** 

Tag Value Type specifies the data type allowed for the value. Currently, two data types are supported: string and a list of strings.

A Key Definition defines the schema of a tag and includes a namespace, tag key, and tag value type.
The Tag Value is the value the user applying the tag adds to the tag key.
eg: Operations.CostCenter=”42″  Operations is the namespace, CostCenter is the tag key, and 42 is the tag value.

## Types Of Tags In OCI

**1) Defined Tags**

* Tag administrator creating and managing all the tags that users will apply to resources.

* Use IAM policy to limit who can create tags to a few select tag administrators, while granting all others in the tenancy only the ability to apply tags.

* The advantage of using a defined tag over a free-form tag is to prevent tag spam.

* Consists of a namespace, a key, and a value.

**2) Free-form Tags**

* It allows users to tags to resources.

* This approach provides no structure.

* Consists of a key & value only.

# Steps To Create Tags (Defined tags)

**Step 1 - Open tag namespaces**

Navigation menu > Governance & Administration > Tag Namespaces

<img width="1527" height="690" alt="image" src="https://github.com/user-attachments/assets/fb1ae8a7-d584-485c-aead-74a12ddd1367" />

**Step 2 - Create a Tag Namespace**

**Click on create tag namespace**

<img width="1529" height="575" alt="image" src="https://github.com/user-attachments/assets/419b04f7-6725-4dc3-9f53-2637ce1befde" />

**Step 3 - Enter Namespace Details**

Suggested to create tags in root level so you can use it for any compartments in tenancy.

Select root then enter the namesspace defination name and fill discription, click on create.

<img width="1526" height="848" alt="image" src="https://github.com/user-attachments/assets/acb7309d-88e3-4360-96c5-7926ca6c562e" />

**Step 4 - Open the Namespace**

Click on newly created namespace

<img width="1533" height="539" alt="image" src="https://github.com/user-attachments/assets/47f108fa-b962-4764-a252-6bacfabc8fdb" />

**Step 5 - Create a Tag Key Definition**

Click on createw tag key defination

<img width="1530" height="933" alt="image" src="https://github.com/user-attachments/assets/3c19d1d0-54ee-4c5b-a582-4cfc43687d3a" />

**Step 6 - Configure the Tag Key**

Enter the required Tag key and its Description then Enable Cost-tracking 

<img width="1534" height="419" alt="image" src="https://github.com/user-attachments/assets/65b1e135-3b3a-4867-a075-5a0bf6579cb2" />


**Step 7: Select the Tag Value Type**

A) Staic Value

B) A List of Values (Prefered)


**Option A: Static Value**


<img width="1527" height="867" alt="image" src="https://github.com/user-attachments/assets/1c3fc349-98a5-4963-9a2b-bcc866dd38a4" />


option B:  A List of Values (Preferred)

 
<img width="1527" height="863" alt="image" src="https://github.com/user-attachments/assets/1ec9e5b7-38c8-4ef4-9505-a32ef48b79d3" />


**Step 8 - Apply Tags to services**

**Option A - Static value**

In this we will assign tags to instance

Step 1 - Go to required instance 
        Click on tags
        Click on ADD option

<img width="1524" height="808" alt="image" src="https://github.com/user-attachments/assets/cb39db70-3f34-4a79-9f8f-758d0f4eaa0e" />


Step 2 - Select created tags from drop down, here we are selecting static tag from list
         Fill up key, here we will create tag for owner so will choose owner name as Krishna.
         Fill value as testing and click on add tags.

<img width="1217" height="809" alt="image" src="https://github.com/user-attachments/assets/1ce4d4ec-a100-4da2-8128-01fc532475f0" />

Step 3 - Check the result
<img width="1528" height="853" alt="image" src="https://github.com/user-attachments/assets/fe81d9b4-223b-481b-86d3-2d33446e4ecb" />


Option B - A list of values

Step 1 - Go to required instance 
        Click on tags
        Click on ADD option

<img width="1535" height="885" alt="image" src="https://github.com/user-attachments/assets/a8bcc9e6-a78e-4c8d-be07-6711944bc456" />

Step 2 - Select created tags from drop down, here we are selecting list of values tag from list
         Fill up key, here we will create tag for environment so fill environment as a key.
         Fill value as test and click on add tags.

<img width="1236" height="806" alt="image" src="https://github.com/user-attachments/assets/286f7f73-0b25-4c9e-b68f-adb1aecd04b2" />

Step 3 - Check the result
<img width="1522" height="705" alt="image" src="https://github.com/user-attachments/assets/14573e66-2c33-401a-8748-9fe84b5f4b64" />

