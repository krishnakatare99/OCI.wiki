# OCI IAM Policy Levels

OCI IAM policies control who can access what resources and what they can do.

## There are mainly 4 permission levels (verbs):

**Inspect →** You can look at the building information.


**Read →** You can enter and look around.

Details Includes inspect plus the ability to view detailed information, configuration metadata, and actual content (eg, getting a specific file or object). Cannot create, delete, or modify.


**Use →** You can use the facilities.

 With Includes read plus the ability to work with existing resources (eg, launching an instance using an existing subnet, attaching a volume). Generally does not allow creating or deleting the primary resource itself.


**Manage →** You have control to change or remove things.

The highest level of access. Includes all permissions from inspect, read, and use, plus full CRUD operations (Create, Read, Update, Delete).
