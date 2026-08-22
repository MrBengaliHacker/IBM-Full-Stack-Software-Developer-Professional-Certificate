# 1. Public Cloud

## Overview

- **Deployment models** indicate:
  - Where the infrastructure resides
  - Who owns and manages the infrastructure
  - How cloud resources and services are made available to users
- The four cloud deployment models are:
  - **Public Cloud**
  - **Private Cloud**
  - **Community Cloud**
  - **Hybrid Cloud**
- In a **Public Cloud**, users access servers, storage, network, security, and applications as services delivered by cloud service providers over the internet.
- Users can provision resources and services through **web consoles and APIs**.
- The cloud provider **owns, manages, provisions, and maintains** the infrastructure.
- Customers pay through:
  - Subscription charges
  - Usage-based fees

## Public Cloud Infrastructure

- Users do not own the servers on which their applications run or the storage used for their data.
- Users do not manage the operation of the servers or determine how the platforms are maintained.
- Public cloud resources are consumed similarly to utilities such as:
  - Water
  - Electricity
  - Gas
- Users make an agreement with the service provider, use the resources, and pay for what they use within a certain period.

## Cost and Scalability

- Public clouds provide significant **Total Cost of Ownership (TCO)** savings.
- The cloud provider bears the:
  - Capital expenses
  - Operational expenses
  - Maintenance expenses
- These expenses include the infrastructure and facilities where it is hosted.
- Scalability can be achieved easily by **requesting additional capacity**.
- However, users do not have direct control over the computing environment.
- Users are subject to the **performance and security** of the cloud provider's infrastructure.

## Public Cloud Providers

Examples of public cloud providers include:

- **Amazon Web Services (AWS)**
- **Microsoft Azure**
- **IBM Cloud**
- **Google Cloud Platform (GCP)**
- **Alibaba Cloud**

- Public cloud providers commonly offer core services such as:
  - Servers
  - Storage
  - Network
  - Security
  - Databases
- Providers also offer a wide range of **niche services** with different payment options.

## Characteristics of Public Cloud

### Multi-Tenant Architecture

- A public cloud uses a **virtualized multi-tenant architecture**.
- Multiple tenants or users share computing resources.
- Public cloud resources reside outside the users' firewalls.
- The provider's pool of:
  - Infrastructure
  - Platforms
  - Software
  is **not dedicated to a single tenant or organization**.

### Resource Allocation

- Resources are distributed on an **as-needed basis**.
- Public cloud resources can be offered through:
  - Subscription models
  - Pay-as-you-go models

## Benefits of Public Cloud

### On-Demand Resources

- Vast on-demand resources are available.
- Applications can respond seamlessly to **fluctuations in demand**.

### Economies of Scale

- A large number of users share centralized cloud resources.
- This enables the public cloud to provide significant **economies of scale**.

### High Availability

- Public clouds have a large number of server and network resources.
- If one physical component fails, services can continue running using the remaining available components.
- This provides **high availability**.

## Concerns with Public Cloud

### Security

Security is a major concern for public cloud users.

Common security concerns include:

- Data breaches
- Data loss
- Account hijacking
- Insufficient due diligence
- System vulnerabilities
- Application vulnerabilities

### Data Sovereignty and Compliance

- Data may be stored in different locations and accessed across national borders.
- Organizations must comply with **data sovereignty regulations** governing:
  - Data storage
  - Data transfer
  - Data security
- Keeping up with regulations and their interpretation can be a concern for businesses.

## Public Cloud Use Cases

### Application Development and Testing

- Organizations use cloud-based applications and platforms to help teams:
  - Build applications
  - Test applications
- This helps reduce **time-to-market** for products and services.

### Fluctuating Capacity and Resources

- Businesses with changing capacity and resource requirements can use public cloud services.
- Resources can be obtained as needed.

### Disaster Recovery and Business Continuity

- Organizations can use public cloud computing resources to build **secondary infrastructures** for:
  - Disaster recovery
  - Data protection
  - Business continuity

### Cloud Storage and Data Management

- Organizations use cloud storage and data management services for:
  - Greater accessibility
  - Easy distribution
  - Data backup

### Outsourcing IT Management

- IT departments can outsource the management of **less critical and standardized business platforms and applications** to public cloud providers.

---

# 2. Private Cloud

## Overview

- The **National Institute of Standards and Technology (NIST)** defines private cloud as cloud infrastructure provisioned for the **exclusive use of a single organization**.
- A private cloud can serve multiple consumers within the organization, such as different business units.
- It may be:
  - Owned by the organization
  - Managed by the organization
  - Operated by the organization
  - Managed or operated by a third party
  - A combination of these
- A private cloud may exist **on-premises or off-premises**.

## Private Cloud Deployment

### Internal Private Cloud

- A private cloud can be provisioned over an organization's **internal infrastructure**.
- It runs **on-premises**.
- The organization owns, manages, and operates the infrastructure.

### External Private Cloud

- A private cloud can be provisioned over a **cloud service provider's infrastructure**.
- The service provider owns, manages, and operates the infrastructure.
- This external private cloud offering is called a **Virtual Private Cloud (VPC)**.

## Virtual Private Cloud (VPC)

- A **VPC** is a public cloud offering that allows an organization to establish its own **private and secure cloud-like computing environment**.
- It operates within a **logically isolated part of a shared public cloud**.
- Organizations can use a VPC to leverage:
  - Dynamic scalability
  - High availability
  - Lower cost of ownership
- The infrastructure and security can be tailored to the organization's specific needs.
- VPCs are offered by most public cloud providers, such as:
  - **IBM**
  - **Amazon**

## Characteristics of Private Cloud

- A private cloud is a **virtualized environment** designed to provide the benefits of public cloud platforms without the perceived disadvantages of an open, shared public platform.
- Developers and business units can leverage:
  - Economies of scale
  - Granular scaling
  - Operational efficiencies
  - User self-service
- Organizations maintain greater control over:
  - Access
  - Security
  - Compliance

## Benefits of Private Cloud

### Internal IT Control

- Organizations can leverage the value of cloud computing using systems directly managed by or under the perceived control of their **internal IT**.

### Better Utilization of Resources

- Organizations can better utilize existing computing resources.
- Existing investments in:
  - Hardware
  - Software
  can be reused.
- This can help reduce costs.

### Scalability

- Private cloud provides better scalability through:
  - **Virtualization**
  - **Cloud bursting**

### Cloud Bursting

- **Cloud bursting** involves using public cloud instances temporarily when additional capacity is required.
- After the demand surge is met, workloads can return to the private cloud.

### Controlled Access and Security

- Organizations can maintain controlled access.
- Security measures can be customized according to specific organizational needs.

### Greater Agility

- Organizations can expand and provision resources in a relatively short amount of time.
- This provides greater **agility**.

## Why Organizations Choose Private Cloud

Organizations may choose private cloud because:

- Applications provide a **unique competitive advantage**.
- There are security concerns.
- There are regulatory requirements.
- Data is highly sensitive.
- Data is subject to strict industry or governmental regulations.

## Private Cloud Use Cases

### Modernizing Legacy Applications

- Private cloud allows organizations to **modernize and unify in-house and legacy applications**.
- Moving applications from dedicated hardware to the cloud allows organizations to leverage:
  - Cloud computing resources
  - Multiple cloud services

### Integrating Private and Public Cloud Services

- Organizations can integrate data and application services from existing applications with **public cloud services**.
- Private cloud computing capability can be used for larger workloads.
- Data can be brought into applications running on the private cloud while leveraging public cloud services.
- This essentially allows organizations to connect their existing data centers with cloud services.

### Application Portability

- **Application portability** is a key feature of cloud platforms.
- Private cloud allows organizations to build applications in one environment and move them to another environment.
- This can be done without compromising **security and compliance**.

### Security and Regulatory Requirements

- Security and regulatory concerns can prevent organizations from moving to a public cloud.
- Highly sensitive data can also be a reason to choose private cloud.
- Private cloud provides on-demand enterprise resources while maintaining greater control over critical **security and compliance** requirements.

---

# 3. Hybrid Cloud

## Overview

- **Hybrid Cloud** is a computing environment that connects an organization's **on-premises private cloud** and **third-party public cloud** into a single flexible infrastructure.
- It allows organizations to choose the optimal cloud environment for each application or workload.
- Workloads can move between private and public clouds as requirements change.
- Organizations can run:
  - Sensitive, highly regulated, and mission-critical workloads on private cloud infrastructure.
  - Less sensitive and more dynamic workloads on public cloud infrastructure.
- With proper **integration and orchestration**, both public and private clouds can be leveraged for the same workload.

## Cloud Bursting

- **Cloud bursting** allows organizations to use public cloud instances temporarily when additional capacity is required.
- After the demand surge is met, workloads can return to the private cloud.
- This allows organizations to handle temporary increases in workload demand without permanently expanding private infrastructure.

## Key Characteristics of Hybrid Cloud

The key characteristics of hybrid cloud are:

- **Interoperability**
- **Scalability**
- **Portability**

### Interoperability

- Public and private cloud services can work together.
- They can understand each other's:
  - APIs
  - Configurations
  - Data formats
  - Authentication mechanisms
  - Authorization mechanisms

### Scalability

- When there is a spike in demand, workloads running on private cloud can leverage additional public cloud capacity.
- This allows organizations to scale resources according to demand.

### Portability

- Organizations are not locked into a specific cloud vendor.
- Applications and data can be moved:
  - Between on-premises and cloud environments
  - Between different cloud service providers

- Hybrid cloud provides the flexibility to use the **best of both worlds**.

## Types of Hybrid Cloud

### Hybrid Mono-Cloud

- A hybrid cloud using **one cloud provider**.
- Combines private cloud and the services of a single public cloud provider.

### Hybrid Multi-Cloud

- An **open standards-based stack** that can be deployed on different public cloud infrastructures.
- Provides greater flexibility to move workloads and environments from one cloud vendor to another.

### Composite Multi-Cloud

- A variant of **hybrid multi-cloud**.
- Provides even more granular flexibility.
- A single application can be distributed across multiple cloud providers.
- Application components can be moved across different cloud services and vendors as needed.

## Benefits of Hybrid Cloud

### Security and Compliance

- Highly regulated or sensitive workloads can be deployed in a **private cloud**.
- Less sensitive workloads can run on a **public cloud**.
- Organizations can maintain greater control over sensitive workloads.

### Scalability and Resilience

- Organizations can quickly scale using public cloud infrastructure.
- Public cloud capacity can be added without affecting other workloads running on the private cloud.
- Scaling can be performed:
  - Quickly
  - Inexpensively
  - Automatically

### Resource Optimization and Cost Savings

- Organizations are not locked into a specific vendor.
- They can make cost-efficient use of their infrastructure budget.
- Workloads can remain where they are most efficient.
- Organizations can:
  - Use private cloud resources where appropriate
  - Provision public cloud environments using **Pay-As-You-Go**
  - Rapidly adopt new tools when needed

## Challenges of Hybrid Cloud

- Hybrid cloud environments can be complex and challenging to deploy and maintain.
- Challenges can involve:
  - Synchronization
  - Redirection
  - Latency
  - Security
  - Portability
  - Interoperability
  - Compatibility of policies
  - Application compatibility
  - Data compatibility

## Hybrid Cloud Use Cases

### SaaS Integration

- Organizations can connect **Software-as-a-Service (SaaS)** applications available in the public cloud with:
  - Existing public cloud applications
  - Private cloud applications
  - Traditional IT applications
- This enables organizations to deliver new solutions through hybrid integration.

### Data and AI Integration

- Organizations can combine new public cloud data sources with existing data and analytics capabilities.
- Public cloud data sources can include:
  - Weather data
  - Social data
  - Internet of Things (IoT) data
  - CRM data
  - ERP data
- These can be combined with:
  - Existing data
  - Analytics
  - Machine Learning
  - AI
- This can help create richer and more personalized experiences.

### Enhancing Legacy Applications

- Organizations can use public cloud services to improve the user experience of on-premises applications.
- Applications can be deployed globally to new devices.
- Organizations can incrementally modernize their core business systems.

### VMware Migration

- Organizations can **lift and shift** on-premises virtualized workloads to a public cloud.
- Workloads can be moved without conversion or modification.
- This can help:
  - Reduce the on-premises data center footprint
  - Enable scaling without additional capital expenditure

### Leveraging Public Cloud Services

- Organizations can integrate data and application services from existing applications with public cloud services.
- Private cloud compute capability can be used for larger workloads.
- Data can be brought into applications running on private cloud while leveraging public cloud services.
- This effectively allows existing data centers to work with cloud services.

## Hybrid Cloud Architecture: Three Key Areas

A hybrid cloud architecture can be considered through three major areas:

### 1. Connectivity

- **Connectivity and interoperability** are core concepts of hybrid cloud architectures.
- Existing on-premises, private cloud, and public cloud environments need to be securely connected.
- Open-source solutions can help establish connectivity, including:
  - Linux-based containers
  - Kubernetes
  - Istio
  - Multi-cluster management tools
  - Message queues
  - Message brokers

### 2. Modernization

- Existing applications may include **monolithic applications** that need to be modernized.
- Applications can be broken into smaller components and moved to public cloud environments.
- Modernization can help applications take better advantage of cloud scalability.
- Modernizing legacy applications is a core part of hybrid cloud architectures.

### 3. Security

- Security and privacy regulations are becoming increasingly important.
- Hybrid cloud allows organizations to continue using existing on-premises assets while securely moving selected assets to public or private cloud environments.
- Organizations can combine:
  - Existing on-premises security
  - Public cloud resources
  - Private cloud resources
- This helps organizations use cloud resources while maintaining required security for their architectures.

---

# 4. Community Cloud

## Overview

- A **Community Cloud** is cloud infrastructure provisioned for the exclusive use of a specific community of consumers from organizations with **shared concerns**.
- Shared concerns may include:
  - Mission
  - Security requirements
  - Policies
  - Compliance considerations
- According to **NIST SP 800-145**, a community cloud may be:
  - Owned, managed, and operated by one or more organizations in the community
  - Owned, managed, and operated by a third party
  - A combination of these
- It may exist **on-premises or off-premises**.

## Why Community Cloud?

Organizations use a community cloud for several reasons:

- Community members can work under the **same set of security controls**.
- Members can share common attributes such as:
  - Citizenship
  - Authorization controls
- Access to resources can be limited through **physical and/or logical controls**.
- Supports **data localization** and some data sovereignty requirements based on the location of community cloud data centers.
- Establishes a **perimeter security model** around the community cloud.

## Implementation of Software-Defined Community Cloud

### Traditional Community Cloud

- Traditional community clouds often depend on **physical separation** from other clouds to establish a security perimeter.
- This approach may not satisfy advanced:
  - Security requirements
  - Manageability requirements
  - Compliance requirements

### Software-Defined Community Cloud

- A modern software-defined community cloud provides the required benefits without strict physical infrastructure constraints.
- **Google Cloud** uses a software-defined approach to provide security and compliance assurances.
- Google community clouds use technologies referred to as **Assured Clouds**.

### Assured Clouds

Assured Clouds can:

- Define communities around common:
  - Projects
  - Security requirements
  - Compliance requirements
  - Policies
- Separate shared community projects from other projects.
- Modify the capabilities of a community boundary through **policy-controlled and audited configuration changes**.

## Traditional vs Software-Defined Community Cloud

| Characteristic | NIST Definition SP 800-145 | Traditional Community Cloud | Software-Defined Community Cloud |
|---|---|---|---|
| **Infrastructure Exclusivity** | Infrastructure is provisioned for exclusive use by a specific community with shared concerns | Separate data centers with separate infrastructure | Each project is effectively a private cloud with isolated infrastructure primitives |
| **Common Security Controls** | All users are subject to common security controls | Same security controls apply across exclusive infrastructure shared by the community | Assured Workloads controls are scoped to the community and enforced through terms of service |
| **Personhood and Citizenship of Support Staff** | Infrastructure may be managed by community organizations, a third party, or a combination | Personnel must be physically located at dedicated facilities | Access management restricts support to personnel with required attributes such as personhood, citizenship, and work location |
| **Data Localization** | Infrastructure may exist on or off premises | Community-dedicated storage devices | Enforced through software |
| **Defined Security Parameter** | Implied by the community definition | The community is the enclave | Each project is its own enclave |

## Software-Defined Community Cloud as a New Type of Government Cloud

### Google Cloud Projects

- In **Google Cloud Platform (GCP)**, a project is a unique logical grouping of **infrastructure primitives**.
- An infrastructure primitive is an atomic unit of capacity in GCP.
- Examples include:
  - Virtual Machine (VM)
  - Persistent Disk (PD)
  - Storage bucket
- Projects are **global resources** that can be assigned infrastructure primitives from any region or zone.
- Every project is separate from other customers' projects.

### Resource Isolation

- Low-level resources such as:
  - Hypervisors
  - Blocks in the distributed block store underlying Google Cloud Storage (GCS)
  - Other infrastructure components
  are isolated through resource abstractions.
- These abstractions enforce isolation **logically and cryptographically**.

### Project as a Private Cloud Enclave

- NIST SP 800-145 defines a **Private Cloud** as cloud infrastructure provisioned for the exclusive use of a single organization comprising multiple consumers.
- When a project is created within GCP, the infrastructure primitives assigned to that project are scoped only to that project.
- This scoping effectively creates an **enclave for each project**.

### Creating a Software-Defined Community Cloud

- When project-level private cloud enclaves are combined with **Assured Workloads constraints**, they become software-defined community clouds.
- These constraints can cover:
  - Data residency
  - Support personnel attributes
  - Security controls common to the community

## Benefits of a Software-Defined Community Cloud

- Helps meet **security and compliance requirements**.
- New hardware, services, and improvements can be accessed faster than with traditional community clouds.
- New cloud technologies can be onboarded and made available more quickly.
- Infrastructure scale can improve overall efficiency.
- Greater infrastructure scale can contribute to improved:
  - Availability
  - Performance
- Security enhancements can be scaled and implemented more quickly.
