# 1. Basics of Storage on Cloud

## Overview

- **Cloud storage** is where data files are saved in the cloud.
- Some storage types must be attached to a **compute node** before they can be accessed.
- Other storage types can be accessed directly through:
  - The public Internet
  - A dedicated private network connection
- Cloud providers:
  - Host cloud storage
  - Secure cloud storage
  - Manage cloud storage
  - Maintain the associated infrastructure
- Cloud storage services allow capacity to be scaled as needed.
- Users generally pay only for the storage they provision, usually on a **per-gigabyte** basis.
- Storage cost varies by storage type.
- In general, storage with faster **read/write speeds** has a higher per-gigabyte cost.

## Types of Cloud Storage

Cloud storage is available in four main types:

- **Direct Attached Storage**
- **File Storage**
- **Block Storage**
- **Object Storage**

## Direct Attached Storage

- **Direct Attached Storage**, sometimes called **Local Storage**, is storage presented directly to a cloud-based server.
- It is effectively located:
  - Within the host server chassis
  - Or within the same rack
- Direct attached storage is **fast**.
- It is normally used to store a server's **operating system**.

### Limitations of Direct Attached Storage

- Direct attached storage is typically **ephemeral**.
- **Ephemeral** means that the storage lasts only as long as the compute resource it is attached to.
- It cannot be shared with other nodes.
- Although RAID techniques can be used, it is not as resilient to failure as other storage types.
- For these reasons, it is generally less suitable for uses other than storing the operating system.

## File Storage

- File storage is typically presented to compute nodes as **NFS Storage**.
- **NFS** stands for **Network File System**.
- NFS storage is connected to compute nodes over a standard **Ethernet network**.
- NFS-mounted storage is commonly used.

### Characteristics of File Storage

- File storage is generally slower than:
  - Direct attached storage
  - Block storage
- This is because data travels over an Ethernet network.
- File storage is generally **lower cost** than direct attached or block storage.
- A major advantage is that file storage can be:
  - Mounted on multiple servers
  - Used by multiple servers at the same time

### File-Based Storage

- File-based storage provides a simple and straightforward approach to storing data.
- It works well for organizing data in a **hierarchical folder structure** familiar to desktop users.

## Block Storage

- Block storage is presented to compute nodes using **high-speed fibre connections**.
- This provides read and write speeds that are typically:
  - Faster than file storage
  - More reliable than file storage
- Block storage is suitable for:
  - Databases
  - Applications where disk speed is important
- Block storage is typically provisioned in **volumes**.
- A volume can be mounted onto a compute node.
- The compute node effectively sees the volume as another **hard drive**.
- Volumes can normally be mounted onto **one compute node at a time**.

## IOPS

- **IOPS** stands for **Input/Output Operations Per Second**.
- IOPS relates to the speed of storage.
- It indicates how quickly data can be:
  - Read from storage
  - Written to storage
- IOPS is commonly discussed with both:
  - File storage
  - Block storage

## Storage Persistence

- **Persistence** is a term used when provisioning File or Block storage.
- It describes what happens to the storage when the compute node it is attached to is terminated.

### Persistent Storage

- If storage is configured to **persist**:
  - It is not deleted when the compute node is terminated.
  - The storage and its data are preserved.
  - The storage can be mounted onto another compute node.
  - The user continues to pay for the storage.

### Ephemeral Storage

- Storage can sometimes be configured to be automatically deleted when the compute node it is mounted to is terminated.
- In this case, it becomes **ephemeral storage**.
- When the storage is deleted:
  - Payment for the storage stops.
  - The stored data is lost unless it has been backed up elsewhere.

## Snapshots

- A **snapshot** is an image of storage at a particular instant.
- Snapshots can be used to back up both:
  - File storage
  - Block storage
- Snapshots are usually fast to create.
- They do not actually write all the data again; instead, they create **metadata**.
- Creating snapshots generally does not require downtime.
- Subsequent snapshots record only changes to the data.
- Snapshots are useful for returning storage to the state it was in at a particular snapshot.
- Snapshots **cannot be used to recover individual files**.

## Object Storage

- **Object storage** is different from File and Block storage.
- Object storage is **not attached to a compute node**.
- It is accessed through an **API**.
- Of the four storage types, Object Storage is:
  - The cheapest
  - The slowest in read/write speed
- From the end user's perspective, Object Storage is effectively **infinite in size**.

### Characteristics of Object Storage

- With File and Block storage:
  - A specific storage capacity is provisioned.
  - The capacity fills up as data is added.
- With Object Storage:
  - Files can continue to be added.
  - The storage does not appear to fill up from the end user's perspective.
  - Users pay for what they use.
- Object Storage is well suited as a repository for **unstructured data**.

### Object Storage Use Cases

Object Storage can store many types of data, including:

- Documents
- Videos
- Logs
- Backups
- IoT data
- Application binaries
- Virtual machine images

## Cloud Storage Comparison

| Storage Type | Access Method | Speed | Sharing | Typical Use |
|---|---|---|---|---|
| **Direct Attached Storage** | Directly attached to compute | Fast | Cannot be shared with other nodes | Operating system |
| **File Storage** | NFS over Ethernet | Slower than direct attached and block | Can be used by multiple servers | Hierarchical file-based data |
| **Block Storage** | High-speed fibre connection | Fast | Normally one compute node at a time | Databases and disk-intensive applications |
| **Object Storage** | API | Slowest | Accessible without attaching to compute | Unstructured data |

---

# 2. File Storage

## Overview

- **File Storage** must be attached to a compute node before it can be accessed and used to store data.
- Compared to Direct Attached Storage, File Storage can be:
  - Less expensive
  - More resilient to failure
  - Less demanding in terms of disk management and maintenance
- File Storage can be provisioned in much larger amounts and presented to a server as a disk.

## Remote Storage Appliances

- File Storage is mounted from **remote storage appliances**.
- The physical disks are contained in separate, specialized hardware.
- These storage appliances connect to compute nodes through the underlying infrastructure in the data center.
- Storage appliances are:
  - Extremely resilient to failure
  - Managed by the cloud service provider
- These appliances can provide services such as **encryption in transit**.

## Network Attached Storage

- File Storage is mounted to compute nodes through an **Ethernet network**.
- The Ethernet network is normally dedicated to the storage task.
- File Storage may therefore be referred to as:
  - **Network Attached Storage (NAS)**
  - **Network File Storage**
  - **NFS**
- **NFS** stands for **Network File System**.

## Network Speed and Bandwidth

- Ethernet network speed can vary depending on network load.
- As an Ethernet network becomes more heavily loaded, its speed or bandwidth can be affected.
- Cloud providers build their storage networks to handle very high volumes of traffic.
- However, **consistent network speed cannot be guaranteed**.
- Therefore, File Storage tends to be used for workloads where consistently high network speeds are not required.

## File Storage Access

- File Storage can typically be mounted onto **more than one compute node at a time**.
- The mounted disk or volume appears as another drive on the compute node.
- The ability to mount File Storage on multiple compute nodes makes it ideal when **common storage** is required.

## File Storage Use Cases

- **Departmental file shares**
- A **landing zone** for incoming files that need to be processed by an application
- A repository of files that a **web service** might access
- File Storage can also be used for other applications, such as databases, when **cost is an important consideration**.
- The trade-off is **speed**.

## IOPS

- When provisioning File Storage, an important consideration is the **IOPS capacity** of the storage.
- **IOPS** stands for **Input/Output Operations Per Second**.
- IOPS refers to the speed at which the storage disks can:
  - Write data
  - Read data
- IOPS measures the speed of the **underlying disks**, not the speed of the network between the storage and compute node.
- A higher IOPS value means faster read/write performance of the underlying disk.
- A higher IOPS value will normally cost more.

### Low IOPS

- If the IOPS value is too low for an application:
  - The storage can become a **bottleneck**.
  - The application can run slowly.

### High IOPS

- If the IOPS value is too high:
  - You may be paying more than necessary for the storage.

## IOPS Example

- A file share may be mounted on **30 different compute nodes**.
- An application writes and requests data to and from the share **60 times per minute**.
- This averages to approximately **1 operation per second**.
- This example shows that different applications can have different **IOPS requirements**.

---

# 3. Block Storage

## Overview

- **Block Storage** breaks files into chunks, or **blocks**, of data.
- Each block is stored separately under a **unique address**.
- Like Direct Attached Storage and File Storage, Block Storage must be attached to a **compute node** before it can be used for workloads.
- Block Storage can be mounted from **remote storage appliances**.
- These appliances provide:
  - High resilience to failure
  - **Encryption in transit**
  - **Encryption at rest**
- Block Storage is mounted to compute nodes as a **volume**.

## Fiber Network and Performance

- Block Storage is connected to compute nodes using a dedicated network of **fiber connections**.
- Signals travel through fiber at the **speed of light**.
- Fiber optic networks are more expensive to build than the Ethernet networks used for File Storage.
- This is one reason Block Storage generally has a **higher price point**.
- The higher-speed and more consistent connectivity makes Block Storage suitable for workloads requiring **low-latency storage**.

## Block Storage Access

- Block Storage is normally mounted onto **one compute node at a time**.
- This differs from File Storage, which can be mounted onto many compute nodes simultaneously.
- Block Storage is therefore not suitable for workloads that require **disk sharing between multiple compute nodes**.

## Block Storage Performance

- Block Storage provides **consistent high-speed storage**.
- It is well suited for workloads that require:
  - Consistently fast storage
  - Low latency
  - High performance
- Examples include:
  - Databases
  - Mail servers

## IOPS

- Block Storage also requires consideration of **IOPS capacity**.
- Cloud providers commonly allow users to specify IOPS characteristics when provisioning storage.
- In some cases, IOPS can be adjusted after provisioning.
- This allows storage performance to be adjusted when:
  - Application requirements change
  - Application usage patterns change

## Block Storage and File Storage

- Both Block Storage and File Storage:
  - Are provided from storage appliances maintained by the cloud service provider.
  - Are normally highly available and resilient.
  - Often provide **encryption at rest and in transit**.

### File Storage

- File Storage is attached using an **Ethernet network**.
- It is sometimes called:
  - **Network Attached Storage**
  - **NFS Storage**
- The speed of the connecting network can vary depending on network load.
- File Storage can be attached to **multiple compute nodes at the same time**.
- It is a good choice when:
  - File sharing is required
  - Workloads do not require extremely fast storage connectivity
  - Cost is an important consideration

### Block Storage

- Block Storage is attached using a **high-speed fiber network**.
- The network provides more consistent and reliable performance.
- Block Storage can normally be attached to **one compute node at a time**.
- It is a good choice when an application needs **consistent, fast access to disk**.
- Databases are a common example.

## Block Storage and Storage Area Network

- Block Storage stores data as **raw blocks**.
- Servers access the storage through a **Storage Area Network (SAN)**.
- Multiple servers can connect to storage through the storage area network.
- Block Storage can provide **low latency** for applications.
- It is suitable for applications requiring:
  - High performance
  - High IOPS
- Block Storage is generally highly redundant.
- Many Block Storage services provide built-in redundancy across the volume.
- If a volume or disk fails, data can be recovered from another location without impacting the application.

## File Storage and Shared Access

- File Storage connects servers to a shared **file share** over a network.
- Multiple servers can access the same file share simultaneously.
- File Storage is highly scalable.
- Multiple file shares can be available across the network.
- Multiple runtimes or servers can access the same file share.
- Multiple simultaneous reads and writes can occur without the data being overwritten.

## Choosing Block Storage or File Storage

### Block Storage Use Cases

Use Block Storage for workloads that require **low latency and high performance**, such as:

- **VMware boot volumes**
- **Transactional databases**
- **Relational databases**

### File Storage Use Cases

Use File Storage when:

- Both **structured and unstructured data** need to be accessed.
- Multiple users or servers need to access the same storage simultaneously.
- Collaborative workloads require simultaneous reads and writes.

Examples include:

- **Web hosting servers** containing text files and media files
- **Collaborative spaces** where multiple users access and modify data simultaneously

## Block Storage vs File Storage

| Feature | **Block Storage** | **File Storage** |
|---|---|---|
| **Data Structure** | Data stored as raw blocks | Data organized as files |
| **Network** | High-speed fiber network | Ethernet network |
| **Latency** | Low | Higher and can vary with network load |
| **Performance** | High and consistent | Lower and variable |
| **Compute Nodes** | Normally one node at a time | Multiple nodes at the same time |
| **Sharing** | Not suitable for shared disk access | Suitable for shared storage |
| **IOPS** | Important for performance | Important for performance |
| **Typical Use** | Databases, boot volumes, high-performance workloads | File shares, web hosting, collaborative storage |
| **Cost** | Generally higher | Generally lower |

---

# 4. Object Storage Overview

## Overview

- **Object Storage** is a cloud storage type used to store data as objects.
- Unlike File and Block Storage, Object Storage does **not need to be connected to a particular compute node**.
- Users provision an **Object Storage service instance** and use an **API (Application Programming Interface)** to:
  - Upload data
  - Download data
  - Manage data
- Object Storage can therefore be used directly by anything that can call an API.
- An underlying compute node is not required.

## Object Storage Cost

- Object Storage is generally **less expensive** than other cloud storage options.
- Its cost is typically based on a **per-gigabyte monthly charge**.
- The exact cost can vary depending on the **storage tier** used.

## Object Storage Capacity

- Object Storage is effectively **infinite** from the user's perspective.
- With File and Block Storage:
  - Users specify the required storage size in gigabytes or terabytes.
  - Users pay based on the capacity provisioned.
- With Object Storage:
  - Users consume only the storage they need.
  - Users pay for the amount of storage they use.
  - Files can continue to be uploaded without the user having to provision additional capacity.

## Unstructured Data

- Object Storage is well suited for storing large amounts of **unstructured data**.
- Unstructured data is not stored using a hierarchical folder or directory structure.
- Object Storage uses **buckets**.
- Objects are stored within buckets using a **structurally flat** organization.

## Buckets

- A **bucket** is a storage container for objects.
- A bucket is somewhat similar to a folder because:
  - It can have a meaningful name.
  - Different buckets can be created for different types of objects.
- A bucket **cannot be placed inside another bucket**.
- When a bucket is created, users do not need to specify its storage size.
- The bucket holds the data placed inside it.
- The cloud service provider ensures that sufficient storage capacity is available.
- Buckets can hold:
  - A few bytes of data
  - Up to multiple petabytes of data
- The amount of data stored can grow or shrink as needed.

## Object Metadata

- When an object is placed in a bucket, it also has **metadata**.
- Metadata is **data about the data**.
- Metadata can include information such as:
  - Object ID
  - Time the data was stored
  - Time the data was last accessed
- Metadata helps applications:
  - Locate objects
  - Access objects
  - Obtain information about the objects

## Resilience and Availability

- The cloud service provider manages the **resilience and availability** of Object Storage.
- Cloud providers may offer different bucket types with different levels of resilience and availability.

### Single Data Center Storage

- Some buckets provide resilience while storing data in **one data center**.
- This can be useful when:
  - Data needs to remain in a particular geographical location.
  - High availability is less important.

### Multi-Zone or Multi-Region Storage

- Some buckets provide high availability by storing data multiple times across:
  - Different data centers
  - Different zones within the same region
  - Multiple regions
- These options generally cost more.
- They provide higher levels of:
  - Resilience
  - Availability

## Object Storage Use Cases

Object Storage is suitable for data that is:

- **Static**
- Does not require fast read/write speeds

Examples include:

- Text files
- Audio files
- Video files
- IoT data
- Virtual machine images
- Backup files
- Data archives

## Object Storage Limitations

- Object Storage is not suitable for running:
  - Operating systems
  - Databases
  - Applications where the contents of files frequently change
- It is intended primarily for storing **static objects** where extremely fast read/write performance is not required.

## Object Storage Tiers

- Cloud providers can offer different types of buckets with different pricing.
- Pricing can be based on:
  - **Resilience and availability**
  - **Frequency at which objects are accessed**
- Different storage tiers can therefore provide different cost and storage characteristics.

## Object Storage vs File and Block Storage

| Feature | **Object Storage** | **File Storage** | **Block Storage** |
|---|---|---|---|
| **Compute Attachment** | Not attached to a compute node | Must be attached | Must be attached |
| **Access** | API | Mounted storage | Mounted volume |
| **Structure** | Flat, bucket-based | Hierarchical files/directories | Blocks |
| **Capacity** | Effectively infinite to the user | Provisioned capacity | Provisioned capacity |
| **Typical Data** | Large amounts of unstructured/static data | Shared files | High-performance workloads |
| **Typical Performance** | Slower | Moderate | Fast |
| **Typical Cost** | Lowest | Higher | Higher |
| **Sharing** | Accessible through API | Multiple compute nodes | Normally one compute node |

---

# 5. Object Storage - Tiers and APIs

## Overview

- Object Storage buckets have different **storage tiers**, also called **storage classes**.
- These tiers are based on **how frequently the data is accessed**.
- Different tiers have different storage and data retrieval costs.

## Object Storage Tiers

### Standard Tier

- The **Standard Tier** is used for objects that are **frequently accessed**.
- It generally has the **highest per-gigabyte storage cost** among the tiers discussed.

### Vault / Archive Tier

- The **Vault or Archive Tier** is used for data that is accessed infrequently.
- Examples include documents accessed:
  - Once or twice a month
  - Less frequently
- It has a **lower storage cost** than the Standard Tier.

### Cold Vault Tier

- The **Cold Vault Tier** is used for data that is accessed very rarely.
- Examples include data accessed:
  - Once or twice a year
- Storage can cost only a **fraction of a US cent per gigabyte per month**.
- Data may be kept offline, so retrieval can sometimes take **hours**.

## Automatic Archiving

- Object Storage can support **automatic archiving rules**.
- If an object is not accessed for a specified period of time, it can automatically be moved to a **cheaper storage tier**.
- The rule can use the object's **metadata** to determine when it should be archived.
- Automatic archiving helps reduce storage costs for infrequently accessed data.

## Object Storage Performance

- Object Storage does **not provide IOPS options**.
- Object Storage is generally **much slower** than File Storage and Block Storage.
- Downloads can typically take **seconds or longer**.
- Data retrieval from Cold Vault storage can sometimes take **hours** because the storage may be kept offline.
- If an application requires **fast access to files**, Object Storage may not be a suitable option.

## Object Storage Pricing

- Object Storage is priced based on the **amount of storage used per gigabyte**.
- There can also be additional charges for **data retrieval**.
- Retrieval charges can be higher for data stored in:
  - Vault tiers
  - Cold Vault tiers
- Therefore, it is important to select the appropriate storage tier based on the **frequency of data access**.

## Object Storage APIs

- Object Storage does not need to be attached to a compute node.
- It is accessed through an **Application Programming Interface (API)**.
- The most common Object Storage API is the **S3 API**.
- The S3 API is based on the S3 Object Storage offered by **AWS**.
- Many cloud providers offer **S3-compatible APIs**.

### Benefits of S3-Compatible APIs

- S3 compatibility allows developers to write applications that can access Object Storage from **multiple cloud vendors**.
- This provides greater portability across different Object Storage providers.

### RESTful API

- The Object Storage API is an **HTTP-based RESTful API**, also called a **RESTful web service**.
- API calls allow applications to:
  - Manage Object Storage
  - Manage buckets
  - Upload objects
  - Download objects

## Object Storage for Backup and Disaster Recovery

- Object Storage can be used by both:
  - New applications
  - Existing applications
- It can provide an effective solution for:
  - **Backup**
  - **Disaster Recovery**
- Object Storage can replace traditional **off-site tape-based backup solutions**.
- It can reduce the time required to restore data.
- Many backup packages support backing up data to the cloud using Object Storage.

### Object Storage vs Tape Backup

- Traditional tape backup requires tapes to be:
  - Physically loaded into tape drives
  - Removed from tape drives
  - Moved off-site for geographical redundancy
- Object Storage can provide a more efficient cloud-based approach to backup and disaster recovery.

---

# 6. CDN - Content Delivery Networks

## Overview

- A **Content Delivery Network (CDN)** is a distributed network of servers that delivers **temporarily stored, or cached, copies of website content** to users.
- Content is delivered based on the user's **geographic location**.
- A CDN stores content at distributed locations around the world.
- This reduces the distance between:
  - Website visitors
  - The website server
- The main benefit of a CDN is **faster Internet content delivery**.

## The Challenge of Global Users

- Websites may have users distributed around the world while the website server is located in only one location.
- For example, a website server may be hosted in **Dallas** while users are located in:
  - Sydney
  - London
  - New York City
  - Los Angeles
- Users located farther away from the website server experience longer network round-trip times.
- The longer the distance, the longer it takes for content to reach the user.
- This can make the website feel **slower**.

## Network Distance and Latency

- The distance between a user and the website server affects the time required to retrieve content.
- Example round-trip times from the lecture:
  - **Sydney → Dallas:** approximately 170 milliseconds
  - **London → Dallas:** approximately 100 milliseconds
  - **New York City → Dallas:** approximately 40 milliseconds
  - **Los Angeles → Dallas:** approximately 30 milliseconds
- These examples demonstrate that users farther from the server can experience higher latency.

## How a CDN Works

- A CDN places **content delivery network endpoints** in many locations around the world.
- Ideally, an endpoint is available near the locations where users are accessing the content.
- When a user requests content:
  1. The content is retrieved by the CDN service.
  2. The content is distributed to CDN locations around the world.
  3. Users retrieve the content from a geographically closer CDN location.
- This reduces the distance between the user and the content.
- The reduced distance significantly decreases the time required to retrieve content.

## CDN Content Distribution

- Without a CDN:
  - Users in different locations communicate directly with the website server.
  - Every request travels to the original server.
- With a CDN:
  - The original content is retrieved from the website server.
  - The CDN distributes the content around the world.
  - Users can retrieve the content from a nearby geographical location.
- This reduces the amount of time required to deliver content to users.

## Benefits for End Users

- The primary benefit of a CDN is **faster website and Internet content delivery**.
- Users can retrieve content from a location closer to them.
- Reduced geographical distance results in:
  - Lower latency
  - Faster content retrieval
  - Better user experience

## Reduced Server Load

- A CDN also provides an indirect benefit by reducing the amount of traffic reaching the original website server.
- Since users retrieve cached content from CDN endpoints:
  - Fewer requests reach the origin server.
  - The load on the original server is reduced.
  - Less server capacity may be required to serve users around the world.

## Increased Uptime

- Reduced traffic and activity at the original server can also contribute to **increased uptime**.
- The origin environment has less work to handle because much of the content delivery is handled by CDN endpoints.

## Security Through Obscurity

- Because users do not directly communicate with the original server as frequently, a CDN can provide an indirect security benefit through **security through obscurity**.
- The original server is less directly exposed to users because content is delivered through CDN endpoints.
