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


