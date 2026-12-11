# Object Storage

Object storage organizes data into objects containing the data, rich metadata, and a unique identifier. This creates a flat namespace (buckets) rather than hierarchical folders. It is designed for unstructured data such as images, logs, backups, videos, sensor data, and analytics datasets.

* Highly scalable: Scales horizontally across nodes and regions. 

* Cost‑efficient: You pay only for capacity used, not provisioned. 

* Durable & resilient: Data is distributed across devices and data centers. 

* Ideal for cloud-native workloads: Data lakes, ML pipelines, analytics, backups, archives.

### Storage tiers in object storage

Object storage platforms offer multiple tiers to optimize cost vs. access speed.

**1. Standard / Hot Tier**

Use: Frequently accessed data; active workloads.

Performance: Fastest retrieval, high availability (e.g., 99.9%).

Cost: Highest storage cost, no retrieval fees.


**2. Infrequent Access / Cool Tier**

Use: Occasionally accessed data such as logs, older datasets.

Performance: Online but slower; retrieval fees apply.

Cost: Lower than Standard; minimum retention periods (e.g., 31 days).


**3. Archive / Cold Tier**

Use: Backups, long‑term records, compliance data.

Performance: Offline; requires restore before reading (up to ~1 hour).

Cost: Lowest storage cost; long retention (e.g., 90 days).


**4. Deep Archive (some providers)**

Use: Data accessed almost never.

Performance: Long restore times.

Cost: Lowest overall.

### When to use object storage instead of block volumes

* Block volumes provide low‑latency, high‑IOPS storage for databases, VMs, and transactional workloads. Object storage is better when:

* You store large amounts of unstructured data (media, logs, backups, analytics).

* You need massive scalability without managing disks or partitions.

* Cost optimization matters, especially for cold or infrequent access data.

* You don’t need POSIX semantics or block‑level random reads/writes.

* You want built‑in durability across regions for backup or archival.


Use block volumes when your workload requires consistent low latency, high IOPS, or mountable storage for operating systems, databases, or VM disks. Use object storage when your priority is scale, durability, and cost efficiency for unstructured or infrequently accessed data.


### Cost Comparison: Block Volume vs Object Storage

Let's see the cost comparision between block volume and object storage for 200 GB.

<img width="1513" height="275" alt="image" src="https://github.com/user-attachments/assets/efa5bf3e-14c6-4131-a9eb-5b2764155e18" />


<img width="1497" height="335" alt="image" src="https://github.com/user-attachments/assets/7f86defc-fa6b-4c0e-81f8-01fb6d3db71c" />

# Bucket Creation

**Step 1. Open Bucket Page**

Navigation menu > Storage > Object Storage & Archive Storage > Buckets

<img width="1526" height="676" alt="image" src="https://github.com/user-attachments/assets/a12844ee-d672-491e-baa3-0229c843202b" />

**Step 2. Create Bucket**

<img width="1519" height="510" alt="image" src="https://github.com/user-attachments/assets/9bd552d3-24d9-4f25-a98d-322a0c5c2f16" />

**Step 3. On create bucket page fill the bucket name**

<img width="928" height="197" alt="image" src="https://github.com/user-attachments/assets/2963ec93-518b-41be-8243-f2ff7df800d5" />

**Step 4. Select bucket scope**

<img width="1533" height="249" alt="image" src="https://github.com/user-attachments/assets/da5da0d6-92e0-483e-b9a9-287fa5aac249" />

OCI provides two bucket scope options:

1. Namespace

The bucket name must be unique within the Object Storage namespace.
Other tenancies can have buckets with the same name in their own namespaces.

2. Region

The bucket name must be unique across the entire region.
No other tenancy can have a bucket with the same name in that region.

**Step 5. Select the Default Storage Tier**

Choose the appropriate storage tier based on how frequently you expect to access the stored objects.

<img width="1522" height="216" alt="image" src="https://github.com/user-attachments/assets/62d3d924-8e76-483e-b3ac-9ae1a3f076de" />

The available storage tiers include:

1. Standard: Suitable for frequently accessed data that needs to be retrieved quickly.

2. Archive: Intended for data that is rarely accessed but needs to be retained for a longer period.

**Step 6: Configure Auto-Tiering**

Auto-Tiering automatically moves eligible objects that are infrequently accessed from the Standard storage tier to a less expensive storage tier.

Here we choose Enabled

<img width="1205" height="112" alt="image" src="https://github.com/user-attachments/assets/08dcb86f-43ee-439a-bf58-6dd0cdfc8de6" />

**Step 7. Enable Object Versioning**

Enable Object Versioning to keep different versions of an object whenever it is uploaded, overwritten, or deleted.

<img width="1502" height="107" alt="image" src="https://github.com/user-attachments/assets/f7beaae4-26b3-4e63-b5a3-a7371302c6b4" />

**Step 8. Enable Object Events**

Enable Emit Object Events to trigger automatic actions whenever an object's state changes using the Events Service.

As of now, we will Disable this option.

<img width="900" height="104" alt="image" src="https://github.com/user-attachments/assets/362f250f-ab86-42ba-ad0d-2262c0655a68" />

**Step 9: Configure Uncommitted Multipart Upload Cleanup**

Enable Uncommitted Multipart Uploads Cleanup to configure automatic cleanup of incomplete multipart uploads.

Multipart uploads divide large files into smaller parts during the upload process. If an upload is not completed, the cleanup configuration can remove uncommitted uploads older than seven days.

<img width="981" height="115" alt="image" src="https://github.com/user-attachments/assets/9b847e48-f734-4534-b7d1-82dcd74dcf7b" />

**Step 10. Select Encryption**

<img width="1014" height="146" alt="image" src="https://github.com/user-attachments/assets/7e87035a-b809-42ca-bada-c5253918f806" />

**Step 11: Click on create the Bucket**

After reviewing all the selected settings, click Create Bucket at the bottom of the page.

<img width="584" height="93" alt="image" src="https://github.com/user-attachments/assets/a4f94f0f-e698-45a1-bc74-2dc65fb34d17" />

**Step 12. Check created bucket**

You can see newly created bucket (sample-bucket) in Buckets list.

<img width="1536" height="523" alt="image" src="https://github.com/user-attachments/assets/a101853e-f239-4a5b-9b1a-c68e1f7e882d" />


# Uploading Objects

**Step 1. Open the created bucket and go to object section**

<img width="1527" height="690" alt="image" src="https://github.com/user-attachments/assets/1155f65f-970b-42b1-80bd-c4a85a5d3423" />


**Step 2. Click Upload objects**
<img width="1535" height="570" alt="image" src="https://github.com/user-attachments/assets/72163e25-d308-4cc8-8b20-3862f4a6ef23" />


**Step 3. Provide an Object Name Prefix**

provide Object name prefix for more accessibility but this field is optional, but it can help organize uploaded objects by adding a common prefix to their names.

<img width="1100" height="257" alt="image" src="https://github.com/user-attachments/assets/5322975e-2d06-49f0-bf38-f572ab105a81" />


**Step 4. Select the Storage Tier**

Choose the storage tier that should be used for the uploaded objects.
<img width="1235" height="221" alt="image" src="https://github.com/user-attachments/assets/32b947a7-4a1a-42a2-a8b3-ece697540152" />

**Storage tier options by OCI**

**1. Standard -** Used for more frequently accessed data

**2. Infrequent Access -** 

  *  Used for occasionally accessed data
*    Lower storage price with minimum retrieval fee

**3. Archive -** Used for rarely accessed data and data that retained for long period.


**Step 5. Select Files from Your Computer**

Choose Files from your Computer (you can choose multiple files) and click Next

<img width="1522" height="801" alt="image" src="https://github.com/user-attachments/assets/555971f4-e719-47ce-96b7-ffccfa5b8041" />


**Step 6. Review and Upload**

Review your inputs and click Upload objects
<img width="1512" height="780" alt="image" src="https://github.com/user-attachments/assets/8eb07d31-cecf-4523-aa83-742c1e89d0c9" />


**Step 7. Complete the Upload**

Wait until the selected files have finished uploading. Once the upload process is complete, click Close.
<img width="1534" height="806" alt="image" src="https://github.com/user-attachments/assets/2668d8f0-a022-4bb5-b278-53b1d989f757" />


**Step 8. Check Uploaded Objects**

Now you will be able to see your uploads inside the bucket also you can notice the prefix is added before the object name
<img width="1520" height="807" alt="image" src="https://github.com/user-attachments/assets/6177c548-6fdc-432c-ac27-cfb2c59e87af" />


# Creating a Pre-Authenticated Request (PAR)

A Pre-Authenticated Request allows access to an Object Storage bucket or a particular object through a special URL. The URL grants the permissions selected during PAR creation without requiring the recipient to sign in to OCI.


**Step 1. Go to the Management Section**

Navigate to the bucket details page and select the Management section
<img width="1530" height="551" alt="image" src="https://github.com/user-attachments/assets/1f17b6b2-b7e7-4e9d-aee3-5100dc2070d0" />


**Step 2. Create a Pre-Authenticated Request**

click on Create Pre-Authenticated Request.
<img width="1474" height="476" alt="image" src="https://github.com/user-attachments/assets/59c214a2-fcf6-4e16-987e-dc1b358a6956" />


**Step 3. Enter a Request Name**

Give the suitable name to identify created request 
<img width="1247" height="175" alt="image" src="https://github.com/user-attachments/assets/319124bb-f6d5-484b-9a93-fca44c68eb14" />

**Step 4. Select the Request Target**

Choose the Pre-Authenticated Request Target.

If you select Object as the target, you will also need to specify the particular object for which access is being provided.

<img width="1347" height="420" alt="image" src="https://github.com/user-attachments/assets/e1a61d1f-ab6b-4f17-8f08-34471d6a92c3" />


**Step 5. Select Access type and Expiration**

<img width="929" height="243" alt="image" src="https://github.com/user-attachments/assets/0ae194b0-23d4-4483-ba42-39c8ca880836" />


**Step 6. Create the Request**

Click Create pre-authenticated request
<img width="1512" height="172" alt="Screenshot 2026-12-11 120121" src="https://github.com/user-attachments/assets/29e82651-076e-4459-824c-fed5e82bef24" />


**Step 7. Copy the PAR URL**

Pre-authenticated request details page will now show up from there copy Pre-authenticated request URL for your records. It will not be shown again and click Close
<img width="1238" height="800" alt="image" src="https://github.com/user-attachments/assets/685430ca-7c14-4272-84f6-6a82dc3b3bdb" />


**Step 8. Test the PAR URL**

For testing the PAR URL, you can paste that URL in browser, and it will open that object


# Creating Lifecycle Policy Rules

**Step 1. Go to bucket details page and click on Policies section**

<img width="1516" height="808" alt="image" src="https://github.com/user-attachments/assets/2836cab3-777d-4a9e-9e31-72bf109f01e5" />


**Step 2. Creating a Lifecycle Rule**

Under Lifecycle policy rules click Create rule
<img width="1517" height="576" alt="image" src="https://github.com/user-attachments/assets/d03a066d-5adb-45f7-ad19-a0214989d751" />


**Step 3. Configure Rule Name**

The rule name helps identify and manage the lifecycle policy within the bucket.
<img width="934" height="171" alt="image" src="https://github.com/user-attachments/assets/d7c4025f-41ae-44be-8ee7-eb3e7c61b6be" />


**Step 4. Select the Target**

<img width="1529" height="271" alt="image" src="https://github.com/user-attachments/assets/cd84d739-5de5-49c5-8ad7-e38869b76627" />


**Step 5. Choose Lifecycle Action**

Select the required Lifecycle Action from the available options.
<img width="984" height="179" alt="image" src="https://github.com/user-attachments/assets/9f007429-6c9f-46bb-aa5f-33fdfd1859a2" />


**Step 6. Configure Number of Days**

Enter the required number of days for the selected lifecycle action and click Create Rule.

This specifies the number of days after which the lifecycle action becomes applicable to eligible objects.
<img width="1085" height="82" alt="image" src="https://github.com/user-attachments/assets/477e942f-50c5-4b47-affb-1dbe21c3a148" />


Step 7. Check IAM Policy Permissions

While opening the Create Lifecycle Rule page, OCI may display a notification indicating that IAM policy statements are missing.

If this message appears, you may see options such as:

* Try to Add Statements

* Copy Statements to Clipboard

If the automatic option does not work, the required policy can be added manually by an administrator with the appropriate permissions.
<img width="896" height="339" alt="image" src="https://github.com/user-attachments/assets/c67a6fd8-9e9d-4903-86e0-4011ee6201b7" />


**Step 8. Create Lifecycle Rule**

check the configuration and click on create rule
<img width="602" height="98" alt="image" src="https://github.com/user-attachments/assets/6cad6b4f-8e21-4090-9618-557ef67f1869" />


# Creating Retention Rules

If you have active retention rules, you can’t update, overwrite, or delete objects and their metadata, or delete buckets, until the retention duration expires, or the retention rule is deleted.

Note: If bucket has versioning enabled (BucketVersioningEnabled) you cannot create retention rule. To suspend Object versioning head over to bucket details page and click on Suspend. If you need you can re-enable it from the same place.

To proceed, open the bucket details page and use the Suspend option for Object Versioning. If required, versioning can be enabled again from the same section.
<img width="1536" height="803" alt="image" src="https://github.com/user-attachments/assets/891b126b-dd73-454b-a7ee-c10864f3f1f0" />
<img width="1532" height="797" alt="image" src="https://github.com/user-attachments/assets/bfe6aade-199e-4470-b024-491fa8110d5d" />


Step 2. Go to the Policies Section
<img width="1535" height="465" alt="image" src="https://github.com/user-attachments/assets/eaf1b1e8-6c58-44c5-8424-c55e20c17a8d" />


**Step 3. Scroll down to Retention Rules and click on create rule**

<img width="1280" height="268" alt="image" src="https://github.com/user-attachments/assets/a90008ce-f6c8-4c5a-8c79-e9e7dc664c5c" />


**Step 4. Enter the Retention Rule Name**

<img width="930" height="168" alt="image" src="https://github.com/user-attachments/assets/58c5cfdc-899a-4791-b69b-00cbf6095c63" />


**Step 5. Select the Retention Rule Type**

OCI provides the following types:

* Time-bound: Prevents object modification for the retention period specified during configuration.

* Indefinite: Keeps objects protected from modification until the retention rule is deleted.
<img width="1326" height="174" alt="image" src="https://github.com/user-attachments/assets/bb415ab4-e54e-4300-8f30-62b1fd9b8580" />


**Step 6. Configure the Retention Duration**

If you select Time-bound, specify the required retention duration using the available Days or Years option.
<img width="909" height="242" alt="image" src="https://github.com/user-attachments/assets/d4996c16-fd6d-45a4-87e1-1e098287b019" />


**Step 7. Create Retention Rule**
Review all the configuration and click on create rule
<img width="1514" height="800" alt="image" src="https://github.com/user-attachments/assets/77ad352f-9712-47a6-a577-e9d49118b41c" />
<img width="1532" height="528" alt="image" src="https://github.com/user-attachments/assets/a40046d9-fa1f-44cf-a400-247e59ea0478" />




