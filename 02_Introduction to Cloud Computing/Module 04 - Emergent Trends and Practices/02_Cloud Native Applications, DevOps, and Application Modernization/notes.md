# 1. Cloud Native Applications

## Overview

- A **Cloud Native Application** is designed or refactored to work according to cloud native principles.
- It is composed of **microservices** that work together while remaining independently scalable and deployable.
- Microservices are often packaged in **containers** for flexibility, scalability, and portability.
- Cloud native applications support **frequent, iterative improvements** without disrupting users.
- They can be used across **hybrid and multi-cloud environments**.

## Cloud Native vs Traditional Applications

- Traditional or **monolithic applications** are built as one large piece of software.
- Monolithic applications tightly couple:
  - User interface
  - Business logic layer
  - Data layer
- Cloud native applications break the application into independent microservices.

## Travel Website Example

A travel website can use separate microservices for different topics:

- Flights
- Hotels
- Cars
- Specials

- Each topic can be implemented as its own microservice.
- Each microservice can roll out new features independently.
- Specials and discounts can scale independently.
- The website is presented to customers as one application.
- Internally, each microservice remains independent.
- Individual services can be scaled or updated without affecting other services.

## Cloud Native Development Principles

Whether creating a new cloud native application or modernizing an existing application, developers follow consistent principles:

### Microservices Architectural Approach

- Break applications down into **single-function microservices**.
- Each microservice focuses on a specific function.

### Containers

- Rely on containers for:
  - Flexibility
  - Scalability
  - Portability

### Agile Methods

- Adopt **Agile methods** to speed up application creation and improvement.
- Use quick, iterative updates based on **user feedback**.

## Cloud Native Application Architecture

Cloud native applications can operate across:

- Private infrastructure
- Public infrastructure
- Enterprise infrastructure
- Hybrid cloud environments
- Multi-cloud environments

The architecture includes several layers.

### Cloud Infrastructure

- Provides the underlying infrastructure.
- Can include:
  - Private cloud
  - Public cloud
  - Enterprise infrastructure

### Scheduling and Orchestration Layer

- Provides control over cloud native workloads.
- Uses **control planes**.
- **Kubernetes (K8s)** is an example of a control-plane technology.

### Application and Data Services Layer

- Provides **backing services**.
- Allows application code to integrate with existing services.
- These services may be available:
  - On other clouds
  - On-premises

### Application Runtimes

- Application runtimes are what were traditionally known as **middleware**.
- They provide the runtime environment required by applications.

### Cloud Native Applications

- Application code is designed, built, and delivered differently from conventional monolithic applications.
- Cloud native application design focuses on independent, scalable, and automated components.

## Benefits of Cloud Native Applications

Cloud native applications can provide:

- **Innovation**
- **Business agility**
- **Enterprise-scale engineering**
- Greater flexibility through standardized and commoditized services
- Faster development and delivery

## Commoditization of the Solution Stack

- As technologies mature and emerge, many services are refactored into lower layers of the solution stack.
- Core services increasingly become standardized and reusable.
- This creates a **lower center of gravity** for core services.
- Developers can therefore focus more on innovation at the application level.

## Cloud Native Application Use Cases

- The lecture states that **everything that lives in the cloud should have a cloud native application design and approach**.
- Cloud native application code should be designed to work effectively with standardized cloud services.

## Standardized Logging and Events

Cloud native applications should use:

- **Standardized logging**
- **Standardized events**
- A **standard catalog** for logging and event messages

- Multiple microservices and cloud native applications can use the same standards.
- Development teams do not need to independently define their own logging and event messages.
- Standardization helps commoditize these services.

## Distributed Tracing

- Cloud native applications need **distributed tracing**.
- Microservices environments contain many moving parts.
- Distributed tracing helps understand and track activity across these components.

## Core Cloud Native Services

Microservices-based applications require several core services, including:

- **Load balancing**
- **Service discovery**
- **Routing**

These services can be commoditized and provided as common infrastructure services.

### Istio

- **Istio** is an example of technology used for core cloud native networking and service capabilities.

### Knative

- **Knative** is an example of a newer project supporting cloud native application environments.

---

# 2. DevOps on the Cloud

## Overview

- **DevOps** combines development and operations with the ability to monitor, analyze, and optimize bottlenecks.
- It is a **collaborative approach** where business owners, development, operations, and quality assurance teams work together to continuously deliver software.
- DevOps applies **Agile and Lean thinking principles** across stakeholders involved in developing, operating, or benefiting from software systems.
- DevOps helps improve:
  - Productivity
  - Customer feedback cycles
  - Collaboration
  - Software delivery speed
  - Reliability

## Development and Operations

### Development Teams

- Development teams need to:
  - Design software
  - Develop software
  - Deliver software
  - Run software reliably and efficiently

### Operations Teams

- Operations teams need to:
  - Identify problems
  - Resolve problems quickly
  - Monitor systems
  - Predict failures
  - Manage the environment
  - Fix issues

### Collaboration

- Combining development and operations with monitoring, analysis, and optimization gives us **DevOps**.
- DevOps encourages collaboration among:
  - Business owners
  - Development teams
  - Operations teams
  - Quality assurance teams
  - Customers
  - Suppliers
  - Partners

## DevOps and Agile and Lean Principles

- DevOps applies **Agile and Lean thinking principles** to stakeholders across the software supply chain.
- Extending Lean principles across the software supply chain improves productivity through:
  - Accelerated customer feedback cycles
  - Unified measurements
  - Enterprise-wide collaboration
  - Reduced overhead
  - Reduced duplication
  - Reduced rework

## Rapid Software Delivery

- Developers can produce software in **short iterations** using a continuous delivery schedule.
- New features and bug fixes can be delivered in rapid cycles.
- Businesses can:
  - Seize market opportunities
  - Reduce the time required to include customer feedback in products

## DevOps Process

The DevOps process involves several continuous practices:

### Continuous Delivery

- Delivers small, well-designed, high-quality increments of software to customers.

### Continuous Integration

- Creates packaged builds from code changes.
- These builds are released as **immutable images**.
- **Immutable** means that when modifications are needed, the entire component is replaced with an upgraded version.

### Continuous Deployment

- Progresses each new packaged build through the deployment lifecycle as rapidly as possible.

### Continuous Monitoring

- Uses tools to help developers understand:
  - Application performance
  - Application availability
- Monitoring can help developers understand application behavior even before applications are deployed to production.

## Delivery Pipeline

- A **Delivery Pipeline** is an automated sequence of steps involved in software delivery.
- The stages include:
  - Ideation
  - Coding
  - Building
  - Deploying
  - Managing
  - Continuous improvement
- Continuous improvement loops back to the **ideation** phase.

## DevOps and Cloud Computing

- DevOps can apply to applications running anywhere.
- There is a particularly compelling case for DevOps with:
  - Cloud-ready applications
  - Cloud-native applications
- Cloud computing platforms provide:
  - Large amounts of compute power
  - Data services
  - Application services
- However, cloud computing also introduces risks and challenges.
- DevOps tools, practices, and processes help address these complexities.
- DevOps enables solutions to be delivered **quickly and reliably**.

## Core DevOps Capabilities for the Cloud

- DevOps best practices allow organizations to programmatically:
  - Provision servers
  - Build middleware
  - Install application code
  - Automate installation processes
- Automated processes should be:
  - Documented
  - Repeatable
  - Verifiable
  - Traceable

## Automated Deployment Pipeline

- Application deployments can involve considerable complexity.
- **Continuous Integration** and **Continuous Deployment** help create a fully automated deployment pipeline.
- The automated deployment pipeline is important throughout the **application development lifecycle**.

## DevOps for Cloud Native Applications

- Cloud native applications form complex distributed systems with:
  - Multiple moving parts
  - Independent technology stacks
  - Rapid release cycles
- DevOps principles define how teams work together to:
  - Build applications
  - Deploy applications
  - Manage applications
- DevOps principles are essential for a cloud native approach.

## Automated Provisioning and Testing

- DevOps best practices include:
  - Automated provisioning
  - Continuous deployment
- These practices allow developers, quality professionals, and other stakeholders to test in:
  - Low-cost environments
  - Production-like environments
- These environments were previously not available as easily.
- This can enhance:
  - Productivity
  - Quality

## Disaster Recovery

- When systems are compromised or struggling to recover from natural disasters, DevOps best practices can help rebuild systems:
  - Quickly
  - Reliably

---

# 3. Application Modernization

## Overview

- Many organizations have large investments in existing applications that are often **siloed in legacy systems** and are difficult and expensive to update and maintain.
- Modernizing these applications can:
  - Accelerate digital transformation
  - Enable organizations to take advantage of new technologies and services
  - Make organizations more responsive to customers and changing market dynamics
- Application Modernization involves three **interrelated transformations**:
  - Architecture
  - Infrastructure
  - Ways of working and delivery
- **Cloud computing** is one of the three main ingredients in Application Modernization.

## Traditional Application Development

- Earlier applications were often **monolithic**.
- They ran on **physical servers**.
- Organizations used **Waterfall-style development**.
- Development involved:
  - Planning phase
  - Development phase
  - Testing phase
- Projects could be planned for a year.

## Distributed Architecture

- Many organizations moved toward **distributed architectures**.
- These were usually related to **Service-Oriented Architecture (SOA)**.
- Applications included:
  - Web services
  - Databases
  - Front ends
- Web services communicated with each other.

## Virtualization

- Applications increasingly ran on **Virtual Machines (VMs)**.
- Organizations could virtualize their infrastructure instead of ordering a new physical server for every new service.
- Virtualization provided greater **resource density**.

## Agile Development

- **Agile development** became a common way of working.
- Organizations began moving away from long, fixed development approaches.

## Microservices

- The next phase involved taking another approach to **Service-Oriented Architecture**.
- The sizes of services were reduced.
- These smaller services are called **Microservices**.
- Microservices are:
  - Very small
  - Very focused
  - More independent
- Microservices move away from much of the heavyweight **XML-based communication** used in SOA toward more **REST-based communication**.
- Services can be changed and shipped independently.

## Cloud

- **Cloud** is the infrastructure transformation associated with Application Modernization.
- Cloud can include:
  - **Public Cloud**
  - **Private Cloud**
- Microservices benefit from cloud infrastructure because a new microservice can be:
  - Put into a container
  - Run immediately
  - Scaled dynamically
- Cloud also benefits from running microservices.
- Dynamic scaling is particularly useful when there are many small services that may need different amounts of resources.
- Dynamic scaling is less useful for a monolithic application that is not distributed.

## DevOps and SRE

- **DevOps** is a key part of modern ways of working and delivery.
- **Site Reliability Engineering (SRE)** is also included as a modern approach.
- DevOps brings together:
  - Developer focus on **speed**
  - Operations focus on **resiliency**
- Cloud provides **programmable infrastructure**.
- Operations teams need to understand resiliency while bringing development skills into infrastructure management.

## Three Interrelated Transformations

- Organizations may think they are going through three separate transformations:
  - Cloud transformation
  - DevOps transformation
  - Microservices transformation
- These transformations are actually **tied together**.
- Microservices need cloud infrastructure to take advantage of:
  - Rapid deployment
  - Dynamic scaling
  - Resilience
- Cloud benefits from microservices because many small services can be dynamically scaled.
- DevOps brings together:
  - Development speed
  - Operational resiliency
- To take advantage of new infrastructure and architectures, organizations need new ways of working.

## Speed and Resiliency

- Application Modernization is connected with **speed and resiliency**.
- Organizations need to:
  - Become more agile
  - Adapt their planning
  - Become more responsive to the business
- Applications need to be designed so they can be:
  - More easily monitored
  - More resilient
  - Able to recognize when a service is failing
  - Able to spin up another service when needed

## Application Modernization

- Application Modernization involves transforming:
  - **Monolithic or Service-Oriented Architectures → Microservices**
  - **Traditional Infrastructure → Cloud**
  - **Traditional Ways of Working → DevOps and SRE**
- These three transformations should be approached **together**.
- Application Modernization works best when organizations approach these transformations in a **holistic fashion**.