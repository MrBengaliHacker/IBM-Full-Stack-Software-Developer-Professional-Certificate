# 1. Introduction to Cloud Computing

## Overview
- Cloud computing provides more **flexibility and scalability** than traditional hosting on a local server.
- Cloud resources can be accessed when required and rapidly provisioned or released.
- The cloud computing model consists of **five essential characteristics, four deployment models, and three service models**.


## Why Cloud Computing Over Traditional Hosting?
- Provides greater flexibility and scalability than traditional local-server hosting.
- Extra bandwidth and resources can be provided quickly when required.
- Reduces the need for complex and costly IT infrastructure upgrades.
- Cloud services can be accessed from anywhere with an Internet connection.
- Helps organizations efficiently deliver and maintain applications.

## NIST Definition of Cloud Computing
The **National Institute of Standards and Technology (NIST)** defines cloud computing as a model that enables convenient, on-demand network access to a shared pool of configurable computing resources that can be rapidly provisioned and released with minimal management effort or service provider interaction.

### Examples of Computing Resources
- Networks
- Servers
- Storage
- Applications
- Services


## Cloud Computing Model
According to NIST, the cloud model consists of:
- **5 Essential Characteristics**
- **4 Deployment Models**
- **3 Service Models**


## Five Essential Characteristics of Cloud Computing

### 1. On-Demand Self-Service
- Cloud resources can be accessed whenever required.
- Services are available on all days of the year.
- Examples include a **24-hour ATM** and a **vending machine**.
- Services may become unavailable due to an outage or security breach.


### 2. Broad Network Access
- Cloud computing resources can be accessed through a network.
- Public cloud services can generally be accessed from anywhere using devices with Internet connectivity and browser capabilities.
- Devices include:
  - Desktops and Laptops
  - Tablets
  - iPads
  - Smartphones
  - E-readers
  - Smart wearables
- Internet access is mandatory for accessing public cloud services.
- For an **on-premises private cloud**, an intranet can be sufficient if the organization does not need public access.


### 3. Resource Pooling
- Consumers save costs by using a shared model.
- Provides cloud providers with **economies of scale**, making the cloud cost-efficient.
- Computing resources are pooled to serve multiple consumers using a **multi-tenant model**.
- Cloud resources are dynamically assigned and reassigned according to demand.
- Customers do not need to concern themselves with the physical location of these resources.


### 4. Rapid Elasticity
- Resources can be increased or decreased according to demand.
- Resources can be:
  - Scaled **up or down** using vertical scaling.
  - Scaled **out** using horizontal scaling.
- Resources can be added when demand increases, such as during an online holiday sale, and reduced after the sales period.


### 5. Measured Service
- Users pay only for what they use or reserve as they go.
- Measured service is also called a **utility model of billing**.
- Users are charged after usage and at the end of a predefined period, similar to monthly electricity charges.
- Measured service does not apply to certain free services mentioned in the lecture, such as:
  - Gmail
  - Hotmail
  - Yahoo
  - Facebook
  - Twitter
  - WhatsApp
  - Cloud service evaluations from AWS, Azure, and GCP

---

# 2. History and Evolution of Cloud Computing

## Overview
- Cloud computing evolved through several technological developments over time.
- Its origins date back to the **1950s**, with large-scale mainframes and time-sharing.
- **Virtual machines, virtualization, hypervisors, and utility computing** played important roles in the evolution of modern cloud computing.
- The **pay-as-you-go model** enabled organizations to move from large capital investments toward paying for computing resources when needed.


## Mainframes and Time-Sharing
- In the **1950s**, large-scale mainframes with high-volume processing power became available.
- **Time-sharing**, also called **resource pooling**, evolved to make efficient use of mainframe computing power.
- Multiple users could access the same:
  - Data storage
  - CPU power
- Users accessed mainframes through **dumb terminals**, whose primary purpose was to provide access to the mainframe.


## Virtual Machines
- In the **1970s**, the release of an operating system called **Virtual Machine (VM)** made it possible to run multiple virtual systems on a single physical node.
- Virtual machines allowed multiple distinct computing environments to exist on the same physical hardware.
- Each virtual machine hosted a **guest operating system**.
- Each VM behaved as though it had its own:
  - Memory
  - CPU
  - Hard drives
- These resources were actually shared between the virtual machines.


## Virtualization
- **Virtualization** became an important technological driver for the evolution of computing.
- As physical hardware was expensive, virtualization helped make better use of available hardware.
- With increasing Internet accessibility, servers were virtualized into:
  - Shared hosting environments
  - Virtual private servers
  - Virtual dedicated servers
- A single physical node could be divided into multiple virtual systems instead of requiring separate physical systems for every workload.


## Hypervisor
- A **hypervisor** is a small software layer that enables multiple operating systems to run alongside each other while sharing the same physical computing resources.
- It logically separates virtual machines.
- It assigns each VM a portion of the underlying:
  - Computing power
  - Memory
  - Storage
- It prevents virtual machines from interfering with each other.
- If one operating system crashes or suffers a security compromise, the other virtual machines can continue working.


## Evolution Toward Cloud Computing
- As virtualization technologies and hypervisors improved, computing resources could be shared and delivered more reliably.
- Companies began making these computing resources available to users who did not have enough physical servers to create their own cloud infrastructure.
- Since servers were already online, new instances could be created quickly.
- Users could request resources from a larger shared pool of available resources.


## Pay-As-You-Go Model
- Users could pay for cloud resources on a **per-use basis**, also known as **pay-as-you-go**.
- This is also called the **utility computing model**.
- Companies and individual developers could pay for computing resources only when they used them, similar to paying for units of electricity.
- The pay-as-you-go model became one of the key drivers behind the emergence of cloud computing.


## CapEx vs OpEx
- The utility computing model allowed organizations to move from a **CapEx model** to a more cash-flow-friendly **OpEx model**.
- Instead of making large capital expenditures on physical hardware, organizations could pay for computing resources when required.
- This model benefited:
  - Companies with little or no hardware.
  - Companies that already owned significant amounts of hardware.
  - Individual developers.


## Scaling Resources
- Organizations could scale workloads according to demand.
- Resources could be:
  - **Scaled up** during usage peaks.
  - **Scaled down** when usage decreased.
- The combination of virtualization, shared resources, rapid provisioning, and pay-as-you-go computing helped give rise to **modern-day cloud computing**.

---

# 3. Key Considerations for Cloud Adoption

## Overview
- Every organization has a unique transformation journey, so its **cloud adoption strategy** is also unique.
- **Agility, flexibility, and competitiveness** are key drivers for moving to the cloud.
- Cloud adoption should avoid business disruption and issues related to **security, compliance, and performance**.
- Cloud adoption provides benefits in three broad categories:
  - Flexibility
  - Efficiency
  - Strategic value


## Infrastructure and Workloads
- Building and operating data centers can be very expensive.
- Cloud computing offers:
  - Low initial costs
  - Pay-as-you-go pricing
  - Potential cost savings
- Not all workloads may be ready to move to the cloud as they are.


## SaaS and Development Platforms
- Organizations need to determine whether paying for application access is more viable than:
  - Purchasing off-the-shelf software.
  - Investing in future software upgrades.
- Cloud platforms can improve **speed and productivity**.
- Applications can be deployed in hours on the cloud compared with weeks or months on traditional platforms.
- Cloud dashboards, real-time statistics, and active analytics can provide person-hour cost efficiencies.


## Benefits of Cloud Adoption

### Flexibility
- Services can be scaled up or scaled back according to requirements.
- Applications can be customized.
- Cloud services can be accessed from anywhere with an Internet connection.
- Cloud infrastructure scales on demand to support fluctuating workloads.
- Organizations can determine their level of control through different **as-a-service options**.
- Users can select pre-built tools and features to create solutions that meet their specific needs.
- Security options such as **encryption** and **API keys** help protect data.


### Efficiency
- Applications can be brought to market quickly without worrying about underlying infrastructure costs and maintenance.
- Cloud applications and data can be accessed from virtually any Internet-connected device.
- Hardware failures do not result in data loss because backups are maintained on the network.
- Cloud computing uses remote resources, reducing the need for organizations to purchase servers and other equipment.
- Organizations can pay for resources on a **use basis**.


### Strategic Value
- Cloud services provide access to innovative technologies.
- Cloud service providers manage the underlying infrastructure.
- Organizations can focus more on their business priorities.
- These capabilities can provide enterprises with a **competitive advantage**.


## Challenges and Risks of Cloud Adoption
Cloud computing also introduces several challenges and perceived risks:

- **Data security** — Loss or unavailability of data can cause business disruption.
- **Governance and sovereignty** issues.
- **Legal, regulatory, and compliance** issues.
- Lack of standardization in how evolving technologies integrate and interoperate.
- Choosing the appropriate **deployment and service models** for specific needs.
- Selecting the right **cloud service providers**.
- **Business continuity and disaster recovery** concerns.


## Mitigating Cloud Adoption Risks
- Cloud adoption is no longer something organizations can consider only for the future.
- Risks can be mitigated through the right:
  - Cloud adoption strategies
  - Technologies
  - Services
  - Service providers

---

# 4. Major Cloud Service Providers

## Overview
- Cloud adoption is growing rapidly, with increasing spending on **public cloud services**.
- Businesses are shifting from asking whether they should adopt cloud computing to determining the best **cloud adoption strategy**.
- Cloud service providers support this growth by offering a wide range of cloud products and services.


## Growth of Cloud Computing
- Gartner forecasts worldwide public cloud spending to grow **20.7% to $591.8 billion**, up from $490.3 billion.
- Global spending on **Desktop as a Service (DaaS)** is expected to reach **$3.2 billion in 2023**.
- Companies are moving from traditional client computing solutions toward subscription-based virtual desktop services.
- Enterprises are expected to spend more on public cloud services than traditional IT solutions.
- Cloud adoption and revenues continue to grow rapidly.


## Major Cloud Service Providers

### Alibaba Cloud
- The largest Chinese cloud computing service provider.
- Provides cloud services for customers and Alibaba's own e-commerce ecosystem.
- Products and services include:
  - Compute
  - Network
  - Storage
  - Security
  - Monitoring and management
  - Communication
  - Analytics
  - IoT
  - Application development
  - Data migration
  - Web hosting


### Amazon Web Services (AWS)
- One of the first providers to enter the cloud computing space.
- Provides infrastructure and platform services to individuals, companies, and governments.
- Uses a **metered, pay-as-you-go model**.
- Products and services include:
  - Compute
  - DevOps
  - Data and analytics
  - IoT
  - Machine learning
  - Networking
  - Content delivery
  - Robotics
  - Serverless computing


### Google Cloud Platform (GCP)
- A suite of cloud computing services providing:
  - Infrastructure
  - Platform
  - Serverless computing environments
- Google also uses GCP internally for products such as **Google Search** and **YouTube**.
- Google Cloud includes products for:
  - Communication
  - Productivity
  - Collaboration
  - Storage

### Google App Engine
- A platform for developing and hosting web applications in Google-managed data centers.
- Automatically allocates and deallocates resources according to demand.


### IBM Cloud
- A **full-stack cloud platform** spanning public, private, and hybrid environments.
- Products and services cover:
  - Compute
  - Network
  - Storage
  - Management
  - Security
  - DevOps
  - Databases
- Prominent offerings include:
  - Bare metal servers
  - VMware
  - Cloud Paks for application modernization
  - Virtual Private Cloud
  - AI
  - IoT
  - Blockchain
  - Data and analytics
- With the acquisition of **Red Hat**, IBM positioned itself as a major hybrid cloud provider.


### Microsoft Azure
- A flexible cloud platform for:
  - Building
  - Testing
  - Deploying
  - Managing applications and services
- Operates through Microsoft-managed data centers.
- Provides global reach through data centers located across multiple regions.
- Provides:
  - Software services
  - Platform services
  - Infrastructure services
- Supports Microsoft-specific and third-party languages, tools, and frameworks.


### Oracle Cloud
- Primarily known for:
  - **Software as a Service (SaaS)**
  - **Database as a Service**
- SaaS applications include:
  - ERP
  - SCM
  - HCM
  - Marketing
  - Sales
  - CX
- Oracle Data Cloud provides a large cloud-based data management platform.
- Helps customers personalize online, offline, and mobile marketing campaigns for targeted audiences.
- Also provides cloud infrastructure and platform services.


### Salesforce
- Specializes in **Software as a Service (SaaS)** focused on **Customer Relationship Management (CRM)**.
- Helps businesses connect with customers, partners, and potential customers.
- Cloud services include:
  - Sales Cloud
  - Service Cloud
  - Marketing Cloud
- Helps customers:
  - Track analytics in real time.
  - Support customers and handle complaints.
  - Monitor customers across social platforms.
  - Route issues to appropriate agents for resolution.


### SAP
- Known for enterprise software and applications running in the cloud, including:
  - ERP
  - CRM
  - HR
  - Finance
- Provides the **SAP Cloud Platform** for building and extending business applications.
- Supports rapid innovation cycles in a secure cloud computing environment managed by SAP.
