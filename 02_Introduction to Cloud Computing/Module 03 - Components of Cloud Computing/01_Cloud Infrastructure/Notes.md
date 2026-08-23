# 1. Overview of Cloud Infrastructure

## Overview

- The infrastructure layer is the **foundation of the cloud**.
- After choosing a cloud service model and cloud type, customers need to plan their **infrastructure architecture**.
- The infrastructure layer consists of physical resources housed in:
  - **Regions**
  - **Zones**
  - **Data Centers**
- Cloud providers typically distribute their IT environments across many regions around the world.

## Cloud Regions

- A **Cloud Region** is a geographic area or location where a cloud provider's infrastructure is clustered.
- Examples of region names include:
  - NA South
  - US East
- Cloud regions are **isolated from each other**.
- If one region is affected by a natural disaster, such as an earthquake, cloud operations in other regions can continue running.

## Cloud Zones

- Each cloud region can contain multiple **Zones**, also called:
  - **Availability Zones**
  - **AZs**
- Zones are typically distinct data centers with their own:
  - Power
  - Cooling
  - Networking resources
- Examples of zone names include:
  - DAL-09
  - us-east-1
- Isolation between zones:
  - Improves fault tolerance
  - Decreases latency
  - Avoids a single shared point of failure
- Availability Zones and the data centers within them are connected to:
  - Other Availability Zones
  - Other regions
  - Private data centers
  - The Internet
- These connections use **very high-bandwidth network connectivity**.

## Cloud Data Centers

- A cloud **data center** is a large room or warehouse containing cloud infrastructure.
- Data centers contain pods and racks with standardized computing resources.
- These resources include:
  - Servers
  - Storage
  - Networking equipment
- A cloud data center contains virtually everything found in a physical IT environment.

## Computing Resources

Cloud providers offer three main compute options:

- **Virtual Servers**
- **Bare Metal Servers**
- **Serverless Computing**

### Virtual Servers

- Most servers in cloud data centers run **hypervisors**.
- Hypervisors are used to create virtual servers or **Virtual Machines (VMs)**.
- VMs are software-based computers created using **virtualization technologies**.
- Customers can provision VMs when needed and run their workloads on them.

### Bare Metal Servers

- Bare metal servers are **physical servers that are not virtualized**.
- Customers can provision bare metal servers when needed.
- Workloads can be run directly on these physical servers.

### Serverless Computing

- Serverless computing provides an **abstraction layer on top of virtual machines**.
- Cloud users can run workloads using serverless computing resources.
- The three compute options will be covered in greater detail in subsequent lectures.

## Storage

- Cloud information and data can include:
  - Files
  - Code
  - Documents
  - Images
  - Videos
  - Backups
  - Snapshots
  - Databases
- Cloud environments provide many different storage options for storing this information.
- Bare metal servers and virtual servers are provisioned with **default storage in local drives**.

## Networking

- Cloud data center networking infrastructure includes traditional networking hardware such as:
  - Routers
  - Switches
- Cloud providers also provide **Software-Defined Networking (SDN)** capabilities.
- SDN allows certain networking resources to be:
  - Virtualized
  - Made available programmatically through APIs
- This makes network:
  - Provisioning easier
  - Configuration easier
  - Management easier

## Public and Private Network Interfaces

- When cloud servers are provisioned, their **public and private network interfaces** need to be configured.

### Public Network Interface

- Connects the server to the **public Internet**.

### Private Network Interface

- Provides connectivity to other cloud resources.
- Helps keep cloud resources **secure**.

### IP Addresses and Subnets

- Cloud network interfaces need:
  - **IP addresses**
  - **Subnets**
- These can be:
  - Assigned automatically
  - Configured manually

## Network Security and Access

- Cloud environments require careful configuration of which:
  - Network traffic
  - Users
  can access cloud resources.
- This can be controlled using:
  - **Security Groups**
  - **Access Control Lists (ACLs)**

## Network Isolation

Cloud providers commonly provide additional networking technologies for security and isolation, including:

- **Virtual Local Area Networks (VLANs)**
- **Virtual Private Clouds (VPCs)**
- **Virtual Private Networks (VPNs)**

## Virtualized Network Appliances

- Traditional hardware network appliances can be virtualized and provided as cloud services.
- Examples include:
  - Firewalls
  - Load balancers
  - Gateways
  - Traffic analyzers

## Content Delivery Networks (CDNs)

- **Content Delivery Networks (CDNs)** distribute content to multiple points around the world.
- Users can access content from a location closer to them.
- This allows content to be delivered **more quickly**.

---

# 2. Virtualization and Virtual Machines

## Overview

- **Virtualization** is the process of creating a **software-based or virtual version** of something.
- Virtualization can be applied to:
  - Compute
  - Storage
  - Networking
  - Servers
  - Applications
- Virtualization is enabled by a component called a **hypervisor**.
- A hypervisor is software that runs above the **physical server (host)**.
- Hypervisors take resources from the physical server and allocate them to **virtual environments**.
- There are two main types of hypervisors:
  - **Type 1**
  - **Type 2**

## Type 1 Hypervisor

- A **Type 1 hypervisor** is installed directly on top of the physical server.
- Type 1 hypervisors are also called **bare-metal hypervisors**.
- They are:
  - Frequently used
  - More secure
  - Lower latency
- Examples include:
  - **VMware ESXi**
  - **Microsoft Hyper-V**
  - **KVM**
- KVM is an **open-source** hypervisor.

## Type 2 Hypervisor

- A **Type 2 hypervisor** has a layer of **host operating system (OS)** between the physical server and the hypervisor.
- Type 2 hypervisors are also called **hosted hypervisors**.
- They are less frequently used than Type 1 hypervisors.
- They are mostly used for **end-user virtualization**.
- Examples include:
  - **Oracle VirtualBox**
  - **VMware Workstation**
- Type 2 hypervisors have **higher latency** than Type 1 hypervisors.

## Type 1 vs Type 2 Hypervisors

| Feature | **Type 1** | **Type 2** |
|---|---|---|
| Other Name | Bare-metal | Hosted |
| Installation | Directly on physical server | On top of a host OS |
| Latency | Lower | Higher |
| Security | More secure | Less secure compared with Type 1 |
| Common Use | Cloud and server environments | End-user virtualization |
| Examples | VMware ESXi, Microsoft Hyper-V, KVM | Oracle VirtualBox, VMware Workstation |

## Virtual Machines (VMs)

- Once a hypervisor is installed, it can be used to create **virtual environments**, also called **Virtual Machines (VMs)**.
- A **Virtual Machine (VM)** is a **software-based computer**.
- A VM operates like a physical computer.
- A VM has:
  - An operating system
  - Applications
- Multiple VMs can run on a single hypervisor.
- The VMs are **independent of one another**.
- The hypervisor manages the resources allocated to the VMs from the physical server.

## Multiple Operating Systems

- Because VMs are independent, different operating systems can run on different VMs on the same physical infrastructure.
- Examples include:
  - **Windows**
  - **Linux**
  - **UNIX**

## VM Portability

- VMs are highly **portable** because they are software-based and independent environments.
- A VM can be moved from:
  - One hypervisor to another
  - One physical machine to another
- This provides greater:
  - Flexibility
  - Portability
  within the environment.

## Benefits of Virtualization

### 1. Cost Savings

- Multiple virtual environments can run on a **single piece of physical infrastructure**.
- This reduces the physical infrastructure footprint.
- This process is known as **consolidation**.
- Organizations can reduce costs associated with:
  - Maintaining servers
  - Electricity
  - Maintenance
- This helps improve the organization's **bottom line**.

### 2. Agility and Speed

- Virtual machines can be created relatively **quickly and easily**.
- Creating a VM is simpler and faster than provisioning an entirely new physical environment.
- Developers can quickly create environments for scenarios such as:
  - Development
  - Testing
- Virtualization makes provisioning new environments **simpler and faster**.

### 3. Lower Downtime

- VMs can be moved from one hypervisor to another hypervisor on a different physical server.
- If a physical host unexpectedly fails, VMs can be moved to another working physical server.
- This provides a **backup and recovery capability** and helps reduce downtime.

## Virtualization and Cloud Computing

- **Virtualization and Virtual Machines are at the center of cloud computing**.
- They provide important benefits such as:
  - Cost savings
  - Agility
  - Speed
  - Lower downtime
  - Flexibility
  - Portability

---

# 3. Types of Virtual Machines

## Overview

- **Virtual Machines (VMs)** are also known as:
  - **Virtual Servers**
  - **Virtual Instances**
  - **Instances**
- Cloud providers offer VMs in different configurations and deployment options for different use cases.
- When creating a virtual server in the cloud, you can specify:
  - **Region**
  - **Zone or Data Center**
  - **Operating System**
  - Storage options
  - Networking options
- You can choose between:
  - **Shared / Multi-Tenant VMs**
  - **Dedicated / Single-Tenant VMs**
- Cloud providers can offer different billing options, such as:
  - Hourly
  - Monthly

## Shared or Public Cloud VMs

- **Shared or Public Cloud VMs** are provider-managed, **multi-tenant** deployments.
- They can be provisioned **on-demand** with predefined sizes.
- Multi-tenant means that the underlying physical server is virtualized and shared across multiple tenants or users.

### VM Sizes and Configurations

- Cloud providers offer different predefined sizes and configurations to support different workloads.
- Configurations can range from:
  - A single virtual core with a small amount of RAM
  - Multiple virtual cores with much larger amounts of RAM
- Examples of workload-specific configurations include:
  - **Compute-intensive workloads**
  - **Memory-intensive workloads**
  - **High-Performance I/O**
- Some providers also offer **custom configurations**.
- Custom configurations allow users to define:
  - Number of cores
  - RAM
  - Local storage characteristics

### Public VM Pricing

- Public VMs are usually priced:
  - By the hour
  - In some cases, by the second
- Some providers also offer **monthly VMs**.
- Monthly billing can provide cost savings when the VM is expected to run for at least a month.
- If a monthly VM is decommissioned before the end of the month, the full monthly charge may still apply.

## Transient or Spot VMs

- **Transient or Spot VMs** use unused capacity in a cloud data center.
- Cloud providers offer this unused capacity at a **much lower cost** than regular VMs of similar sizes.
- The cloud provider can **de-provision** a transient VM at any time to reclaim the resources for regular, higher-priced VMs.
- Because these VMs can be terminated when cloud capacity decreases, they are best suited for workloads that can tolerate interruption.

### Use Cases for Transient or Spot VMs

- **Non-production workloads**
- Application testing
- Application development
- Stateless workloads
- Scalability testing
- Big data workloads
- High-Performance Computing (HPC)

- They are useful when workloads need to run at a **low cost** and can tolerate the risk of losing the VM.

## Reserved Virtual Server Instances

- **Reserved virtual server instances** allow customers to reserve capacity and guarantee resources for future deployments.
- Users:
  1. Reserve a desired amount of virtual server capacity.
  2. Choose a reservation term.
  3. Provision instances from the reserved capacity when needed.
- Common reservation terms include:
  - **1 year**
  - **3 years**
- The reserved capacity is guaranteed within the selected data center for the duration of the contract.

### Benefits of Reserved Instances

- Longer-term commitments can provide **lower costs** compared with hourly or monthly instances.
- They are useful when an organization knows it will require a certain level of cloud capacity for a specific period.
- If reserved capacity is exceeded, additional capacity can be obtained using:
  - Hourly VMs
  - Monthly VMs
- Not all predefined VM families or configurations may be available as reserved instances.

## Dedicated Hosts

- **Dedicated hosts** provide **single-tenant isolation**.
- Only your VMs run on a dedicated host.
- This allows your VMs to make exclusive use of the full capacity and resources of the underlying physical hardware.
- When provisioning a dedicated host, you specify:
  - Data center
  - POD
- You then assign specific VM instances to the dedicated host.
- This provides **maximum control over workload placement**.

### Use Cases for Dedicated Hosts

Dedicated hosts are typically used to meet:

- **Compliance requirements**
- **Regulatory requirements**
- **Specific software licensing terms**

## Types of Virtual Machines – Comparison

| VM Type | Main Characteristic | Typical Use |
|---|---|---|
| **Shared / Public VM** | Multi-tenant, provider-managed, on-demand | General workloads |
| **Transient / Spot VM** | Uses unused capacity at a lower cost but can be de-provisioned | Testing, development, stateless, big data, HPC |
| **Reserved Instance** | Capacity is reserved for a fixed term | Predictable long-term workloads |
| **Dedicated Host** | Single-tenant physical host | Compliance, regulations, licensing requirements |

---

# 4. Bare Metal Servers

## Overview

- A **bare metal server** is a **single-tenant, dedicated physical server**.
- The physical server is dedicated to a single customer.
- The cloud provider places the physical server in a rack within a data center.
- The cloud provider manages the server **up to the operating system (OS)**.
- If hardware or rack connection problems occur, the provider fixes or replaces the hardware and reboots the server.
- The customer is responsible for administering and managing everything else on the server.

## Bare Metal Server Configuration

- Bare metal servers can be:
  - **Pre-configured** by the cloud provider for specific workload packages
  - **Custom-configured** according to customer requirements
- Configuration can include:
  - Processors
  - RAM
  - Hard drives
  - Specialized components
  - Operating system
- Customers can also install their **own operating system**.
- Customers can install certain hypervisors that are not available from the cloud provider.
- This allows customers to create their own:
  - Virtual machines
  - Virtual machine farms

## GPUs

- Bare metal servers can include **GPUs**.
- GPUs are designed to accelerate:
  - Scientific computation
  - Data analytics
  - Professional-grade virtualized graphics rendering

## Provisioning and Cost

- Bare metal servers are physical machines, so they take longer to provision than virtual servers.
- **Preconfigured builds** can take approximately **20–40 minutes** to provision.
- **Custom builds** can take approximately **3–4 hours** to provision.
- Provisioning times vary by cloud provider.
- Because bare metal servers are dedicated to a single client, they are generally **more expensive** than similarly sized virtual machines.
- Unlike virtual servers, **not all cloud providers offer bare metal servers**.

## Benefits and Capabilities

- Bare metal servers are fully customizable.
- They can support demanding workloads and environments.
- They are intended for:
  - Long-term use
  - High-performance workloads
  - Highly secure environments
  - Isolated environments
- Clients have **full access and control** over bare metal servers.
- No hypervisor is required.
- Underlying physical server hardware is not shared with other customers.

## Bare Metal Server Use Cases

Bare metal servers are well suited for:

- **High-Performance Computing (HPC)**
- Data-intensive applications
- Big data analytics
- GPU-intensive solutions
- ERP
- CRM
- AI
- Deep learning
- Virtualization
- Applications requiring high levels of security control
- Applications traditionally run in on-premises environments

## Bare Metal vs Virtual Servers

| Feature | **Bare Metal Servers** | **Virtual Servers** |
|---|---|---|
| **Hardware** | Dedicated physical hardware | Shared underlying physical hardware |
| **Tenancy** | Single-tenant | Multi-tenant |
| **Provisioning** | Slower | Rapid |
| **Performance** | Highest performance | Can be limited by shared hardware |
| **Security** | High security and isolation | Shared underlying hardware |
| **Cost** | Higher | Lower |
| **Scalability** | Less flexible to provision quickly | Elastic and scalable |
| **Control** | Complete flexibility, control, and transparency | Less direct control over underlying hardware |
| **Management** | Higher management and operational overhead | Lower overhead |

## When to Use Bare Metal Servers

- Bare metal servers work best for **CPU-intensive and I/O-intensive workloads**.
- They excel when the highest level of:
  - Performance
  - Security
  is required.
- They can satisfy **strict compliance requirements**.
- They provide complete:
  - Flexibility
  - Control
  - Transparency
- However, they come with additional **management and operational overhead**.

---

# 5. Secure Networking in the Cloud

## Overview

- As cloud adoption increases and digital data faces rapidly increasing **cybersecurity threats**, building secure cloud networks is crucial.
- Building a cloud network is similar to deploying a network in an **on-premises data center**.
- The main difference is that cloud environments use **logical instances of networking elements** instead of physical devices.
- For example:
  - Physical **Network Interface Controllers (NICs)** are represented by **virtual NICs (vNICs)** in cloud environments.
- Cloud networking functions are delivered **as a service** rather than through rack-mounted physical devices.

## Cloud Network

- To create a cloud network, the first step is to define the network size.
- The network size is established by defining an **IP address range**.
- The IP address range establishes the boundaries of the cloud network.

## Virtual Private Cloud (VPC)

- Cloud networks are deployed in logically separated networking spaces.
- **Virtual Private Clouds (VPCs)** provide logically separated segments of cloud networks.
- VPCs can be divided into smaller segments called **subnets**.
- Logically segmented cloud networks are private carveouts of the cloud.
- They provide:
  - The security of private clouds
  - The scalability of public clouds

## Subnets

- Cloud resources are deployed into **subnets**.
- Resources can include:
  - Virtual Machines (VMs)
  - Virtual Server Instances (VSIs)
  - Storage
  - Network connectivity
  - Load balancers
- Subnets allow users to deploy enterprise applications using the same **multi-tier architecture concepts** used in on-premises environments.
- Subnets are also the main area where **security is implemented** in the cloud.

### Access Control Lists (ACLs)

- Every subnet is protected by **Access Control Lists (ACLs)**.
- ACLs serve as a **subnet-level firewall**.

### Security Groups

- Security groups can be created within a subnet.
- Security groups provide security at the **instance level**, such as for VSIs.

## Three-Tier Application Example

- After creating a subnet, **VSIs and storage** can be added to run applications.
- A three-tier application may require:
  - Web access VSIs
  - Application tier VSIs
  - Backend database VSIs
- These VSIs can be separated into different security groups:
  - Web-facing VSIs → One security group
  - Application VSIs → Second security group
  - Database VSIs → Third security group

## Public Gateway

- Web-facing VSIs need **Internet access**.
- A **public gateway** can be added to the network.
- The public gateway enables users to access applications through the **Internet tier**.

## Virtual Private Network (VPN)

- Enterprises may want to extend their on-premises resources into the cloud.
- **Virtual Private Networks (VPNs)** can securely connect on-premises resources to cloud environments.
- VPNs provide secure connectivity between the environments.

## Load Balancers

- When many subnets and workloads are deployed, applications need to remain responsive.
- **Load balancers** help ensure the availability of bandwidth for different applications.
- They help support application responsiveness and availability.

## Dedicated High-Speed Connectivity

- Enterprises using hybrid cloud environments can use **dedicated high-speed connections** between cloud and on-premises resources.
- Dedicated connections can provide a more secure and efficient alternative to public connectivity solutions.
- Some cloud providers offer dedicated connectivity services.
- For example, **IBM Cloud Direct Link** allows organizations to extend on-premises resources to the cloud as needed.

---

# 6. Containers

## Overview

- **Containers** are executable units of software in which application code is packaged together with its:
  - Libraries
  - Dependencies
- Containers allow applications to run consistently across:
  - Desktops
  - Traditional IT environments
  - Cloud environments
- Containers are:
  - Small
  - Fast
  - Portable
- Unlike virtual machines, containers do not need to include a **guest operating system** in every instance.
- Containers can leverage the features and resources of the **host operating system**.

## Containerization

- **Containerization** is a technology for packaging applications and their required dependencies into containers.
- Container technology has existed for many years.
- In **2008**, the Linux kernel introduced **C Groups (Control Groups)**, which helped pave the way for modern container technologies.
- Container technologies include:
  - Docker
  - Cloud Foundry
  - Rocket
  - Other container runtimes

## Virtual Machines vs Containers

### Virtual Machine Architecture

A VM-based environment consists of:

- Hardware
- Host operating system
- Hypervisor
- Guest operating system
- Binaries and libraries
- Application

- A VM requires a **guest OS** in addition to the host OS.
- The guest OS and its binaries and libraries consume additional resources.
- Even a lightweight application can require a relatively large VM because of the guest OS and dependencies.

### Scaling with Virtual Machines

- When the same application is deployed across multiple VMs, each VM requires its own:
  - Guest OS
  - Binaries
  - Libraries
- This duplicates operating system dependencies and consumes more resources.
- Scaling applications with VMs can therefore result in significant resource consumption.

## Application Compatibility

- Applications may work correctly on a developer's local machine but encounter **incompatibilities** when deployed to production.
- This can create problems between development and production environments.
- Such incompatibilities can get in the way of:
  - Agile DevOps
  - Continuous Integration
  - Continuous Delivery

## Containerization Process

Container creation and deployment generally follows a **three-step process**:

### 1. Manifest

- The process begins with a **manifest** that describes the container.
- In Docker, this is a **Dockerfile**.
- In Cloud Foundry, a manifest is used to describe the application.

### 2. Image

- The manifest is used to create a **container image**.
- Examples include:
  - Docker image
  - ACI (Application Container Image) in Rocket
- The specific image format can vary between container technologies.

### 3. Container

- The final result is an actual **container**.
- A container contains the:
  - Application
  - Runtime
  - Libraries
  - Binaries
  needed to run the application.

## Container Architecture

- Container-based environments use:
  - Hardware
  - Host operating system
  - Container runtime engine
  - Containers
- Instead of a hypervisor, containers use a **runtime engine**.
- The runtime engine is responsible for running containers.
- Examples include:
  - **Docker Engine**
  - Other container runtime engines

## Deploying Containers

The container deployment process can be summarized as:

1. Create a **Dockerfile** or equivalent manifest.
2. Build the **container image**.
3. Push the image to a **registry**.
4. Deploy and run the container.

## Containers vs Virtual Machines

| Feature | **Virtual Machines** | **Containers** |
|---|---|---|
| **Guest OS** | Required for each VM | Not required for each container |
| **Dependencies** | Guest OS, binaries, and libraries are duplicated | Applications share the host OS resources |
| **Resource Usage** | Higher | Lower |
| **Portability** | Portable | Highly portable |
| **Scaling** | Requires additional VMs and their dependencies | Lightweight containers can be scaled more efficiently |
| **Runtime** | Hypervisor | Container runtime engine |

## Resource Efficiency

- Containers are more lightweight because they do not require a separate guest OS.
- Multiple containers can run while sharing the host OS resources.
- When multiple containers are deployed, fewer resources are consumed compared with deploying the same applications in separate VMs.
- If some container processes are not using CPU or memory, those shared resources can become available to other containers running on the same hardware.

## Containers and Cloud-Native Architecture

- Container technology supports **cloud-native architectures**.
- Containers allow applications to be more modular.
- Individual application components can be scaled independently.

### Example: Node.js and Python Applications

- Suppose a Node.js application needs to access a third-party cognitive API.
- A separate Python application can provide the service needed to interact with that API.
- In a VM-based approach, placing both applications in the same VM would make it difficult to scale one independently of the other.
- A container-based approach allows the applications to run in **separate containers**.
- The Node.js application and Python application can therefore be scaled independently.
- Shared unused CPU and memory resources can also be utilized by other containers.

## Benefits of Containers

- **Portability** across different environments
- Lightweight and fast deployment
- More efficient resource utilization
- Easier application scaling
- Independent scaling of application components
- Supports modular application architectures
- Helps reduce development and production incompatibilities
- Supports **Agile DevOps**
- Supports **Continuous Integration and Continuous Delivery**
- Enables cloud-native application architectures
