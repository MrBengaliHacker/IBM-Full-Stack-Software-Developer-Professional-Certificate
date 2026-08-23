# 1. What is Cloud Security - Part 1
## Overview

- **Cloud Security** is essential as organizations adopt cloud computing and digital transformation.
- Organizations use cloud-based tools and technologies to improve their infrastructure and services.
- If cloud technologies are not used securely, organizations can face **external threats** that can affect business security.
- Organizations using interconnected cloud technologies require appropriate **cloud security procedures and technologies**.
- Cloud computing provides different **as-a-service models**, including:
  - **Infrastructure-as-a-Service (IaaS)**
  - **Platform-as-a-Service (PaaS)**
  - **Software-as-a-Service (SaaS)**

## Data Security Responsibility

- Cloud services allow organizations to offload many time-consuming IT-related tasks.
- Third-party cloud providers follow security best practices and maintain the integrity of their servers.
- However, **data asset management remains the responsibility of the organization** using the services.
- As cloud environments evolve, security threats also become more advanced.
- Threats can target cloud providers because of a lack of transparency in:
  - Data movement
  - Data access
- Organizations need to maintain **compliance** and obtain the appropriate approvals when managing client data stored in the cloud.
- Successful cloud infrastructure deployment depends on appropriate **countermeasures** against modern cyberattacks.

## 2. Cloud Security Challenges

Cloud security solutions are required in:

- **Private cloud environments**
- **Public cloud environments**
- **Hybrid cloud environments**

### Lack of Visibility

- In a public cloud environment, it can be difficult to track:
  - Who is accessing organizational data
  - Which cloud services are being used outside the organization

### Multitenancy

- Multiple client infrastructures may be hosted by the same cloud computing provider.
- Services may be compromised when attackers target other businesses hosted by the same provider.

### Access Management and Shadow IT

- Organizations may find it difficult to restrict unfiltered access to cloud services.
- Access can come from different:
  - Devices
  - Geographical locations

### Misconfiguration of Assets

- Misconfigured cloud assets can contribute to breached records.
- Examples include:
  - Inappropriate privacy settings
  - Retaining default administrative passwords

## 3. Evolving Cloud Security Threats and Risks

### Insider Threats

- Insider threats can be caused by:
  - Current employees
  - Former employees
  - Business partners
  - Contractors
  - Anyone who previously had access to systems or networks
- Insiders may abuse their existing access permissions.
- Insider threats can be difficult for external security systems to detect.

### Distributed Denial-of-Service (DDoS)

- A **Distributed Denial-of-Service (DDoS)** attack targets an enterprise server by overwhelming it with traffic from multiple synchronized systems.
- The lecture discusses **Simple Network Management Protocol (SNMP)** in relation to attacks involving:
  - Modems
  - Printers
  - Switches
  - Routers
  - Servers

### Data Breach

- A **data breach** can occur because of weaknesses in an organization's cloud security measures.
- Malicious users may gain access to sensitive data and misuse it.
- A data breach can result in:
  - Financial loss
  - Reputation loss

## 4. Shared Responsibility Model

- The **Shared Responsibility Model** is a cloud security framework in which an organization hands off certain IT security responsibilities to the cloud computing provider.
- The cloud provider and the user are responsible for different aspects of security.
- Both parties work together to provide complete security coverage.
- Different shared security models apply to:
  - **IaaS**
  - **PaaS**
  - **SaaS**

### IaaS Security Responsibilities

- The cloud provider is responsible for the **physical security** of the infrastructure in its data centers.
- The IaaS user is responsible for the security of:
  - Software
  - Operating system required to run applications
  - Data

### PaaS Security Responsibilities

- The cloud provider secures the platform, including:
  - Operating system
  - User subscriptions
  - Login credentials
- The user is responsible for the security of:
  - Code
  - Data
  - Other content produced on the platform

### SaaS Security Responsibilities

- The cloud provider is responsible for almost every aspect of security, including:
  - Underlying infrastructure
  - Service application
  - Data produced by the application
- Users still have security responsibilities, such as protecting their **login credentials**.

---

# 2. What is Cloud Security - Part 2

## Overview

- Organizations are migrating workloads to **hybrid cloud environments**, increasing the **threat attack surface**.
- This expansion can result in new:
  - Data security challenges
  - Compliance challenges
- Organizations require a robust **data-centric cybersecurity program** to protect their data.
- Organizations also require centralized visibility and monitoring against:
  - Unauthorized access
  - Data exposure
  - Data theft
- Data security maturity can be improved across:
  - People
  - Process
  - Technology

## Data Security Capabilities

### Critical Data Assets

- Identify the most critical data assets.
- Identify:
  - Who has access to them
  - How they are protected

### Data Loss Prevention

- Prevent data loss by:
  - Detecting policy violations
  - Preventing policy violations
  - Enforcing policy violations
- These measures help avoid accidental data loss.

### Data Security Governance

- Establish:
  - Processes
  - Metrics
  - Continuous steady-state data discovery
  - Data classification

### Database Security

- Monitor database security.
- Enforce data protection and compliance policies across hybrid cloud environments.

## Cloud Identity and Access Management

- Organizations need to manage **access controls and authentication** in cloud environments.
- Develop **Cloud Identity and Access Management (IAM)** strategies that work with:
  - **Zero Trust architecture**
  - Risk protection
  - Continuous authentication of users to resources

### Cloud IAM Considerations

- Modernize at your own pace according to business requirements.
- Retain existing investments and on-premises applications while gradually introducing the appropriate cloud IAM architecture.
- Cloud IAM can complement or replace existing frameworks.
- Establish a **Zero Trust implementation** to:
  - Provide centralized access control
  - Preserve client confidentiality
  - Reduce insider threats
  - Secure remote resources
- Zero Trust securely connects:
  - The right users
  - To the right data
  - At the right time
  - Under the right conditions
- Zero Trust also protects the organization from cyber threats.
- Cloud IAM should be scalable for millions of users or transactions without major infrastructure modification.

## Cloud Network Security

- **Cloud network security** refers to the security measures, technology, policies, controls, and processes used to protect data on:
  - Public cloud networks
  - Private cloud networks
  - Hybrid cloud networks
- Extending a network to a cloud environment creates security implications.
- Organizations need to deploy and manage network security built directly on the cloud.

### Benefits of Cloud Network Security

- **Centralized security monitoring and management**
- Easy management and updating of granular policies
- Real-time detection and powerful prevention against:
  - Intrusions
  - DDoS attacks
  - Other web-based attacks
- Automated configuration and management to:
  - Eliminate misconfiguration errors
  - Maintain control over traffic
- Encryption services to protect data:
  - At rest
  - In transit
- Centralized protection and management of:
  - Identity
  - Access

## Cloud Security Best Practices

Cloud security best practices consist of three phases:

1. **Identify** cloud usage state and risks
2. **Protect** the cloud system
3. **Respond** to attacks and attempts to attack

### Phase 1: Identify

- Identify how data is accessed.
- Detect unknown cloud usage.
- Check configurations for cloud services.
- Monitor for signs of malicious usage of cloud data.

### Phase 2: Protect

- Assign protection policies.
- Encrypt sensitive data.
- Formulate policies for data sharing.
- Restrict data sharing to unknown devices.
- Implement a **bot protection and mitigation solution**.
- Use a proper **anti-malware solution**.

### Phase 3: Respond

- Add additional authentication and verification steps for high-risk access scenarios.
- Add new policies for new cloud services.

## NIST Cybersecurity Framework

- The **National Institute of Standards and Technology (NIST)** provides best practices and principles for establishing a secure and sustainable cloud computing framework.
- NIST's five pillars of a cybersecurity framework are:
  1. **Identify**
  2. **Protect**
  3. **Detect**
  4. **Respond**
  5. **Recover**

## Cloud Security Posture Management

- **Cloud Security Posture Management (CSPM)** is an emerging technology in cloud security.
- CSPM solutions address a common error in many cloud environments: **misconfigurations**.
- CSPM also helps with the deployment of core components of cloud security, including:
  - Identity and Access Management (IAM)
  - Regulatory compliance management
  - Traffic monitoring
  - Threat response
  - Risk mitigation
  - Digital asset management

## Emerging Trends in Cloud Security

- The increase in cloud adoption motivates cybercriminals to target organizations in cloud environments.
- Organizations can remain vulnerable to cyberattacks even when adequate security measures are implemented.
- Current major trends in cloud security include:
  - **Cybersecurity mesh**
  - **Zero Trust security models**
  - **Hybrid and multi-cloud environments**
  - **Cloud-native tools and applications**
  - **DevSecOps**
  - **Securing remote workforces**
  - **AI and Machine Learning for threat detection**
- The focus is on:
  - Privacy
  - Data protection regulations

---

# 3. Policies and Principles of Access Management

## Policies

- A **policy** is a set of rules and guidelines that determines how users access and protect cloud resources.
- Policies help:
  - Maintain security
  - Ensure compliance
  - Mitigate risks

### Policy Format

A policy typically includes:

- **Title**
- **Scope**
- **Objective**
- **Policy statement**
- **Roles and responsibilities**
- **Compliance and enforcement**
- **Review and revision**

## Service Provider and Customer-Managed Policies

- **Service Provider Policies** govern the security of:
  - Infrastructure
  - Data centers
  - Services
- They cover areas such as:
  - Physical security
  - Network security
  - Data encryption
  - Access controls
  - Incident response
- **Customer-Managed Policies** allow customers to tailor security according to:
  - Requirements
  - Industry regulations
  - Risk tolerance
- They can include:
  - Additional security controls
  - Access restrictions
  - Data protection measures
  - Compliance frameworks
- Combining both types provides a comprehensive security framework.

## Principle of Least Privilege

- Users should receive only the **minimum permissions necessary** to perform their tasks.
- This minimizes:
  - Unauthorized access
  - Accidental misuse
- It also limits potential damage from compromised accounts.

## User Access Levels

- Users may require access to the **cloud console (GUI)** for:
  - Resource provisioning
  - Monitoring
  - Administration
- Software developers may require access to the **development environment**, including:
  - Tools
  - APIs
  - Services
- Developers may interact with cloud infrastructure using:
  - APIs
  - Command-line interfaces (CLIs)
- Some users may require access to both the console and development environment.

## Identity and Access Management (IAM)

- **IAM** manages and authenticates user identities and access to cloud resources.
- It ensures only authorized individuals have access to sensitive:
  - Systems
  - Applications
  - Data
- IAM centralizes:
  - User provisioning
  - Authentication
  - Authorization
- It makes granting and revoking access rights easier.
- IAM helps:
  - Enhance security
  - Protect sensitive information
  - Enforce compliance
  - Streamline user-access administration

## Standard Password Policy

A standard password policy may include:

- Minimum password length
- Uppercase and lowercase letters
- Numbers
- Special characters
- Password expiration
- Password history
- Account lockout
- Multi-factor authentication
- User awareness and training

- Specific requirements depend on the organization's needs, requirements, and risk assessments.

## Identity Provider Standards

- Identity provider standards define how **Identity Providers (IdPs)** and **Service Providers (SPs)** exchange authentication and identity information securely.
- Two widely used standards are:
  - **SAML**
  - **OpenID Connect**

### SAML

- **Security Assertion Markup Language (SAML)** is an XML-based standard for exchanging authentication and authorization data between IdPs and SPs.
- It enables:
  - **Single Sign-On (SSO)**
  - Identity federation
- Users can authenticate once with an IdP and access multiple SPs.
- SAML assertions contain information about a user's identity and attributes.

### OpenID Connect

- **OpenID Connect** is a modern standard built on **OAuth 2.0**.
- It provides authentication and identity federation.
- Users authenticate through an OpenID provider and obtain an **ID token** containing identity information.
- Service providers can use the ID token to authenticate users and provide access to resources.

---

# 4. Identity and Access Management

## Overview

- According to the **Cloud Security Report by Cybersecurity Insiders**, the top cloud security concern of cybersecurity professionals is **data loss and leakage**.
- The biggest perceived vulnerability to cloud security is **unauthorized access** through:
  - Misuse of employee credentials
  - Improper access controls
- This is followed by **insecure interfaces and APIs**.
- **Identity and Access Management (IAM)**, also known as access control, works as the **first line of defense**.
- IAM allows organizations to:
  - Authenticate users
  - Authorize users
  - Provide user-specific access to cloud resources, services, and applications.

## Types of Cloud Users

A comprehensive security strategy needs to address:

- Organizational users
- Internet and social-based users
- Third-party business partner organizations
- Vendors

There are three main types of users:

### Administrative Users

- Include:
  - Cloud platform administrators
  - Operators
  - Managers
- Typically create, update, and delete application and service instances.
- Need insight into their team members' activities.
- An attacker using an administrative account can:
  - Steal data from production database service instances
  - Deploy malicious applications inside the customer's domain
  - Deface or destroy existing applications

### Developer Users

- Include:
  - Cloud application developers
  - Platform developers
  - Application publishers
- Are authorized to:
  - Read sensitive information
  - Create applications
  - Update applications
  - Delete applications

### Application Users

- These are the users of **cloud-hosted applications**.

## Key Components of Identity and Access Management

### Authentication

- **Authentication**, or the identity service, enables applications deployed to the cloud to authenticate users at the application level.
- Authentication can be based on different identity providers, including:
  - Cloud directory
  - Social identity providers such as Google, LinkedIn, Facebook, and Twitter
  - Enterprise-hosted identity provider
  - Cloud-hosted identity provider
- **API keys**, or unique identifiers, can be passed into an API to identify the calling application or user.

### Multifactor Authentication

- **Multifactor Authentication (MFA)** is used to combat identity theft by adding an additional layer of authentication.
- Examples include:
  - Single-use passwords or PINs
  - Certificates
  - Tokens
  - Risk-based authentication
- Risk-based authentication can consider:
  - Changes in the user's location
  - Past activity
  - Preferences

### Cloud Directory Services

- Cloud Directory services are used to securely manage:
  - User profiles
  - Associated credentials
  - Password policies
- A directory service within a cloud means that cloud-hosted applications do not need to use their own user repository.

### Reporting

- Reporting provides:
  - A user-centric view of access to resources
  - A resource-centric view of access by users
- Reports typically provide information about:
  - Which users have access to which resources
  - Which users have changes in access rights
  - Which access is being exploited by each user
  - Under which conditions access is being used

### Audit and Compliance

- **Audit and compliance** is a critical service within the IAM framework for both:
  - Cloud providers
  - Cloud consumers
- Auditors use these processes to validate implemented controls against:
  - An organization's security policy
  - Industry compliance
  - Risk policies
- Auditors also report deviations.

## User and Service Access Management

- User and service access management enables cloud application and service owners to:
  - Provision customer user profiles
  - De-provision customer user profiles
  - Provision partner user profiles
  - De-provision partner user profiles
  - Provision vendor user profiles
  - De-provision vendor user profiles
- This can be done with minimal human interaction.
- Access control is streamlined based on:
  - Role
  - Organization
  - Access policies defined by the owner.

## Securing Administrative and Developer Accounts

- Administrator and developer accounts provide access to sensitive information.
- Organizations require maximum control over the entire lifecycle of these users to reduce the risk of account compromise.
- Controls that can help secure these accounts include:
  - Provisioning users by specifying roles on resources for each user
  - Password policies controlling special characters, minimum password lengths, and similar settings
  - Multifactor authentication such as time-based one-time passwords
  - Immediate de-provisioning of access when users leave or change roles

## Access Groups

- Cloud providers offer **Identity and Access Management services** that typically allow organizations to:
  - Create access groups
  - Add users to access groups
  - Manage access for existing users
- An **access group** is a group of users and service IDs.
- The same access can be assigned to all entities in the group through one or more access policies.
- Access groups provide a more streamlined access assignment process compared with assigning access individually to each user.
- They also help reduce the number of policies in an account.

## Access Policies

- **Access policies** define how users, service IDs, and access groups in an account are given permission to access account resources.
- An access policy includes three main components:

### Subject

- The **subject** can be:
  - Users
  - Service IDs
  - Access groups

### Target

- The **target** is the resource or provisioned service offering to which access is provided.

### Role

- The **role** defines the actions allowed on the target of the policy.

---

# 5. Cloud Encryption

## Overview

- **Encryption** plays a key role in protecting data security and privacy, especially in public cloud environments.
- Encryption is often referred to as the **last line of defense** in a layered security model.
- Cloud encryption can provide:
  - Data encryption
  - Data access control
  - Key management
  - Certificate management

## Encryption

- **Encryption** is the process of scrambling data so that it becomes illegible.
- An encryption system has two main parts:
  - **Encryption algorithm** — defines the rules used to transform data into illegible data.
  - **Decryption key** — defines how encrypted data is transformed back into legible data.
- Encryption ensures that only authorized users can access sensitive data.
- If encrypted data is accessed or intercepted without authorization, it is unreadable and meaningless.

## Cloud Encryption Services

- Cloud providers offer different cloud encryption services, including:
  - Limited encryption of identified sensitive data
  - End-to-end encryption of all data uploaded to the cloud
- Data can be encrypted when received by the cloud provider.
- Encryption keys may be provided to customers so they can decrypt data when needed.
- Encryption keys must be managed securely.
- If encryption keys are lost, the encrypted data cannot be read.

## Three States of Data

Data needs protection in three states:

1. **Data at rest**
2. **Data in transit**
3. **Data in use**

### Encryption at Rest

- Protects data while it is physically stored in:
  - Databases
  - Storage layers
- Depending on application and business requirements, encryption options include:
  - Encryption for block and file storage
  - Built-in encryption in object storage
  - Database encryption services

### Encryption in Transit

- Protects data while it is transmitted from one location to another.
- It includes:
  - Encrypting data before transmission
  - Authenticating endpoints
  - Decrypting and verifying data on arrival
- **Secure Sockets Layer (SSL)** and **Transport Layer Security (TLS)** are commonly used protocols.
- They are used for:
  - Secure website access
  - Data moving between servers and services within the cloud

### Encryption in Use

- Protects data while it is being used in memory for computations.
- Allows computations to be performed on **encrypted text** without needing to decrypt the data.

## Cloud Storage Encryption

Cloud storage encryption can be:

- **Server-side encryption**
- **Client-side encryption**

### Server-Side Encryption

- Occurs after cloud storage receives the data but before the data is written to disk and stored.
- Customers can:
  - Create and manage their own encryption keys, known as **customer-supplied encryption keys**
  - Generate and manage encryption keys using key management services offered by the cloud storage provider, known as **customer-managed encryption keys**

### Client-Side Encryption

- Occurs before data is sent to cloud storage.
- Users can use encryption keys and algorithms that are not visible to the cloud provider.
- This makes it virtually impossible for cloud providers to decrypt the hosted data.

## Multi-Cloud Data Encryption

- Enterprises operating in multi-cloud environments need a **singular data protection strategy** across:
  - On-premise deployments
  - Hybrid cloud deployments
  - Multi-cloud deployments
- Some cloud providers offer multi-cloud data encryption services with features such as:
  - Data access management
  - Integrated key management
  - Sophisticated encryption
- These services help protect sensitive workloads regardless of where the data resides.

### Multi-Cloud Data Encryption Console

A multi-cloud data encryption console can be used to:

- Define and manage access policies
- Create encryption keys
- Rotate encryption keys
- Manage encryption keys
- Aggregate access logs

## Encryption and Security Risk

- Encryption does not eliminate data security risk.
- Instead, it separates the security risk from the data itself by moving security to the **encryption keys**.
- Encryption keys must be managed and protected against threats to keep the data secure.

## Key Management Services

- Cloud provider **Key Management Services** help perform lifecycle management for encryption keys used in:
  - Cloud services
  - Customer-built applications
- They enable customers to:
  - Encrypt sensitive data at rest
  - Create cryptographic keys
  - Manage the entire lifecycle of cryptographic keys
- When keys remain in the customer's possession, data is protected from:
  - Cloud service providers
  - Other users

## Encryption Key Management Best Practices

- Store encryption keys separately from the encrypted data.
- Take key backups off-site and audit them regularly.
- Refresh encryption keys periodically.
- Implement **multifactor authentication** for:
  - Master keys
  - Recovery keys

---

# 6. Cloud Monitoring - Basics and Benefits

## Overview

- Cloud-based deployments can be complex.
- Monitoring performance across an entire stack of applications and services can be time-consuming and resource-intensive.
- **Cloud monitoring solutions** assess data, application, and infrastructure behaviors for:
  - Performance
  - Resource allocation
  - Network availability
  - Compliance
  - Security risks and threats
- Cloud monitoring is not just about automated tools. It also includes the **strategies, practices, and processes** used to analyze, track, and manage cloud-based services and applications.
- It provides actionable insights that can improve:
  - Availability
  - User experience

## Benefits of Cloud Monitoring

Cloud monitoring helps to:

- Accelerate the diagnosis and resolution of performance incidents.
- Control the cost of monitoring infrastructure.
- Mitigate the impact of abnormal situations through proactive notifications.
- Get critical Kubernetes and container insights for dynamic microservice monitoring.
- Troubleshoot applications and infrastructure.

## Cloud Monitoring Solutions

Cloud monitoring solutions provide organizations with visibility and control over their entire cloud-based infrastructure.

They provide:

- **Real-time data** with round-the-clock monitoring of:
  - Virtual machines
  - Services
  - Databases
  - Applications
- **Multilayer visibility** into application, user, and file access behavior across cloud-based applications and services.
- **Advanced reporting and auditing** capabilities to help ensure regulatory standards are met.
- **Large-scale performance monitoring integrations** across multicloud and hybrid cloud environments.

## Types of Cloud Monitoring

Cloud monitoring solutions can be categorized into:

1. **Infrastructure Monitoring**
2. **Database Monitoring**
3. **Application Performance Monitoring**

### Infrastructure Monitoring

- Helps identify:
  - Minor and large-scale hardware failures
  - Security gaps
- Allows developers and administrators to take corrective action before problems affect user experience.

### Database Monitoring

- Helps track:
  - Processes
  - Queries
  - Service availability
- Helps ensure the accuracy and reliability of database management systems.

### Application Performance Monitoring

- **Application Performance Monitoring (APM)** measures application:
  - Availability
  - Performance
- Provides tools needed to troubleshoot issues in an application's environment.
- APM solutions help:
  - Improve user experience
  - Meet application and user Service Level Agreements (SLAs)
  - Minimize downtime
  - Lower overall operational costs

## Cloud Monitoring Best Practices

### End-User Experience Monitoring

- Leverage end-user experience monitoring solutions to capture application performance from the perspective of end users.
- These solutions monitor user journeys and track parameters such as:
  - Application response time
  - Frequency of use under varied conditions
- These insights can significantly improve customer experience.

### Unified Monitoring

- Consider moving all aspects of infrastructure under **one unified monitoring platform**, including:
  - Private clouds
  - Public clouds
  - Hybrid clouds
- This provides complete visibility and helps manage KPIs in one place for performance optimization.

### Monitor Cloud Usage and Costs

- Use monitoring tools to track:
  - Usage of cloud resources
  - Cost of cloud resources and services

### Increase Monitoring Automation

- Increase cloud monitoring automation to gain significant operational efficiencies.

### Simulate Outages and Breach Scenarios

- Simulate:
  - Outages
  - Breach scenarios
- This helps evaluate how effectively monitoring tools:
  - Capture failures
  - Alert against failures
