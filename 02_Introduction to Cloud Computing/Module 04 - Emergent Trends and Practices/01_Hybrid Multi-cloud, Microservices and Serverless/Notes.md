# 1. Hybrid Multi-Cloud

## Overview

- **Hybrid Cloud** connects an organization's on-premise private cloud and third-party public cloud into a single infrastructure for running applications.
- **Multi-Cloud** is a cloud adoption strategy that uses a mix of cloud models from different service providers, including:
  - Public
  - Private
  - Managed
- These services can be used across:
  - Infrastructure
  - Platform
  - Software
- **Hybrid Multi-Cloud** allows organizations to leverage the best cloud models and services across different service providers.
- Applications and workloads can work seamlessly across multiple clouds.

## Cloud Scaling

- Cloud scaling is one of the main reasons for adopting cloud computing.
- An organization may have on-premise infrastructure that can support a certain amount of user load.
- User load can increase and decrease throughout the year in response to specific holidays.
- Scaling on-premise infrastructure to handle peak demand involves:
  - Upfront costs
  - Costs of upkeep
- Cloud allows organizations to:
  - Scale up in response to increased load
  - Automatically deprovision resources when they are no longer needed

## Composite Cloud

- A **Composite Cloud** consists of applications that are spread across multiple cloud environments.
- Different components of an application can run in different cloud environments.

### Flower Delivery Service Example

- A flower delivery service has on-premise architecture running:
  - Web UI
  - Billing APIs
  - Rewards Framework
- The service is based in the EU and its European customers are satisfied.
- North American customers experience performance problems around:
  - Veterans Day
  - Thanksgiving

### Hybrid Multi-Cloud Architecture

- The organization can compose its application across multiple cloud environments.
- Data centers in America can be used to handle increased demand.
- The **Rewards Framework** can remain on-premise in Europe.
- The **Billing APIs** and **Web UI** can be moved to a cloud platform in a North American data center.
- This allows specific portions of the application to scale according to American holidays while the EU portions remain individually scaled.
- The organization can therefore achieve **global scaling** using hybrid or multi-cloud architecture.

## Modernization

- Hybrid and multi-cloud can be used to modernize existing applications.
- The lecture states that approximately **80% of enterprise applications are still on-premise**.
- Airline companies provide an example of modernization.

### Airline Reservation System

- An airline may have a **reservation system running on-premise**.
- To create new experiences for end users, it can create a mobile application.
- The mobile application can use a **mobile backend running in a public cloud**.
- The mobile backend works with the existing reservation service.
- This allows the airline to modernize its system and create **new user experiences**.

### Flight Delay Recommendation

- Flight delays can cause dissatisfaction because travelers may need to rebook flights.
- Airlines can use cloud capabilities to create a **recommendation feature**.
- The feature can help travelers book new flights when a delay occurs.
- The recommendation feature connects to the mobile backend service.
- Users can book flights through their phones as soon as a flight is delayed.
- This can:
  - Improve the airline's bottom line
  - Lead to happier users

## Data and AI

- The airline industry also uses hybrid and multi-cloud for **Data and AI**.
- Airlines have large amounts of historical data collected over many years.
- This includes historical data about **unplanned aircraft maintenance**.
- The lecture states that **30% of all delay time** in the airline industry is related to unplanned maintenance.

### Machine Learning and AI

- Airlines can connect large volumes of legacy data with:
  - Machine Learning
  - AI capabilities
- This allows them to use **predictive analytics**.
- Predictive analytics can provide insights before:
  - Errors occur
  - Unplanned maintenance occurs
- This can:
  - Improve the airline's bottom line
  - Lead to happier users
  - Create a more efficient airline industry

## Major Use Cases

The lecture covers four major use cases for hybrid and multi-cloud platforms:

1. **Cloud Scaling**
2. **Composite Cloud**
3. **Modernization**
4. **Data and AI**

### Flower Delivery Service

- Cloud Scaling
- Composite Cloud

### Airline Industry

- Modernization
- Data and AI

## Preventing Vendor Lock-In

- Another reason for adopting a **Hybrid Multi-Cloud strategy** is to prevent lock-in to a specific vendor's cloud platform.
- Organizations gain flexibility to move workloads:
  - From one cloud platform
  - To another cloud platform
- Workloads can be moved between cloud platforms as the need arises.

---

# 2. Microservices

## Overview

- **Microservices architecture** is an approach in which a single application is composed of many **loosely coupled and independently deployable** smaller components or services.
- These services typically have:
  - Their own stack
  - Their own containers
- Microservices communicate with one another using:
  - APIs
  - Event streaming
  - Message brokers
- Application components can be developed and updated more efficiently by multiple developers working independently.
- Teams can use different stacks and runtime environments for different components.
- Components experiencing high load can be **scaled independently**, reducing the waste and cost associated with scaling entire applications.

## From Monolithic Applications to Microservices

- In the past, software was commonly built as **large monolithic applications**.
- A team of developers could spend months constructing a large application using a common code base.
- Developers were responsible for writing every part of the application from start to finish.
- Today, developers can use large amounts of existing code as the foundation of applications.
- Cloud development platforms provide an ecosystem of code that can be easily and securely integrated into applications.
- Instead of one large development team building one huge application, developers can work in **small independent teams**.
- These teams write smaller amounts of code called **microservices**.
- Microservices break large applications down into their **core functions**.

### Examples of Microservices

Examples of core application functions include:

- **Search**
- **Recommendations**
- **Customer Ratings**
- **Product Catalogs**

- Each microservice is developed independently.
- The microservices work together on a cloud development platform to create a functioning application.

## Containers and Microservices

- A **container** is the distribution method for each microservice.
- Containers deliver the microservice code where it needs to run.
- Containers are **plug-and-play**.
- If one microservice is not working properly, developers can remove it and replace it with another microservice without disrupting the rest of the application.

## Microservices in Action: Dream Game

- **Dream Game** is an online streaming media service.
- Ron is a soccer fan who missed watching his team's crucial semi-final match.
- He logs into Dream Game to watch the match later.
- The homepage initially shows the most popular content among Dream Game users.
- Ron searches for the match he wants to watch.

### Content Catalog Microservice

- The first microservice is the **Content Catalog**.
- It contains millions of games offered by Dream Game.
- A small development team organizes each piece of content using **metadata**.
- This metadata is used by the Search Function microservice.

### Search Function Microservice

- The second microservice is the **Search Function**.
- It uses the content metadata to capture Ron's search results.
- The results are compared with the Dream Game catalog.

### Recommendations Microservice

- The third microservice is **Recommendations**.
- It captures data about the most popular content among Dream Game users.
- This microservice generates the homepage that Ron sees when he logs in.

## Microservice Containers

- The Content Catalog, Search Function, and Recommendations microservices are each placed in **separate containers**.
- The containers are ready to join the application.
- Before they can work together, the microservices need a way to find one another.

## Service Discovery

- **Service Discovery** creates a roadmap that allows microservices to find and communicate with one another.
- It enables the different microservices to discover each other within the application.

## API Communication

- Once microservices find each other, they communicate using an **Application Programming Interface (API)**.
- When Ron searches for his favorite soccer team:
  - The Search microservice communicates with the Content Catalog.
  - The communication takes place through an API.
  - The Content Catalog provides information related to what Ron is searching for.

## Updating the Recommendations Microservice

- The development team working on the **Recommendations** microservice updates its code.
- They add an **analytics algorithm**.
- The analytics algorithm compares:
  - Ron's viewing history
  - Ron's preferences
  - Popular content among other users
  - Soccer fans
  - Viewers in Ron's geographical region
  - Viewers in Ron's demographic

- Because developers do not need to create all the code from scratch, they can deploy the new functionality in **a matter of days**.

## Independent Deployment and Updates

- The Recommendations microservice can be updated while the other microservices continue functioning normally.
- The updates happen **behind the scenes**.
- The other microservice containers continue operating normally.

## Personalized User Experience

- When Ron next checks Dream Game, instead of seeing only the most popular or newest content, he receives a **personalized playlist**.
- The playlist continues to refine itself as the system learns more about:
  - His viewing habits
  - His preferences
- As a result, Ron can find his favorite team's latest game more quickly.

## Benefits of Microservices

- Microservices allow developers to:
  - Quickly innovate applications in parallel
  - Work independently on different application components
  - Deploy updates more efficiently
  - Use different stacks and runtime environments for different components
  - Scale individual components independently

- Microservices also help businesses:
  - Reduce waste and cost when scaling applications
  - Keep up with changing customer interests
  - Grow with their customers

---

# 3. Serverless Computing

## Overview

- **Serverless** is an approach to computing that offloads common infrastructure management tasks to cloud providers.
- These tasks include:
  - Scaling
  - Scheduling
  - Patching
  - Provisioning application stacks
- This allows developers to focus on:
  - Application code
  - Business logic
- Serverless does **not** mean there are no servers.
- It means management of the underlying physical or virtual servers is removed from the users.
- The serverless computing environment allocates resources as needed by applications.

## Key Attributes of Serverless Computing

- The serverless model requires developers to perform no:
  - Server provisioning
  - Application stack installation
  - Software installation
  - Infrastructure operation
- Serverless computing runs code **on-demand** on a **per-request basis**.
- Resources scale transparently according to the number of requests being served.
- Users pay only for the resources being used.
- Users do not pay for **idle capacity**.
- This differs from cloud virtual servers, where users pay for VMs as long as they are running, even when they are idle.

## Infrastructure Abstraction

- Serverless abstracts the infrastructure away from developers.
- Code is executed as **individual functions**.
- Each function runs inside a **stateless container**.
- No prior execution context is required to serve a request.
- With each new request, a new instance of the function is invoked.

## Serverless Example

- A serverless platform can be placed between:
  - The front end of a website
  - A storage layer
- Individual functions can perform specific tasks.

### Text Translation Example

- A website sends text files to a serverless application.
- The serverless application:
  1. Receives the text files.
  2. Creates translations in different languages.
  3. Stores the translated files in cloud storage.
  4. Sends links to the translated files back to the user.

## Serverless Computing Services

Examples of serverless computing services include:

- **IBM Cloud Functions**
  - Based on **Apache OpenWhisk**
- **AWS Lambda**
- **Microsoft Azure Functions**

## Applications Suitable for Serverless

- Serverless may not be the best fit for every application or scenario.
- Application characteristics should be evaluated to ensure they align with serverless architecture patterns.

Applications that can qualify for a serverless architecture include:

- **Short-running stateless functions**
  - Typically running for seconds or minutes
- **Seasonal workloads**
  - Workloads with varying off-peak and peak periods
- **Production workloads with significant idle time**
- **Event-based processing**
- **Asynchronous request processing**
- **Stateless microservices** that can be built as functions

## Serverless Use Cases

Serverless architectures are well suited for:

- **Data processing**
- **Event processing**
- **Internet of Things (IoT)**
- **Microservices**
- **Mobile backends**

### Microservices

- Serverless is well suited to supporting microservices architecture.
- This is supported by:
  - Automatic scaling
  - Rapid provisioning
  - Pricing that does not charge for idle time

### Data Processing

Serverless is suitable for structured:

- Text
- Audio
- Images
- Video

Common tasks include:

- Data enrichment
- Data transformation
- Data validation
- Data cleansing
- PDF processing
- Audio normalization
- Thumbnail generation
- Video transcoding

### Parallel Tasks

Serverless can be used for parallel tasks such as:

- Data searching
- Data processing
- Genome processing

### Data Stream Ingestion

Serverless can work with different types of data streams, including:

- Business data streams
- IoT sensor data
- Log data
- Financial market data

## Challenges of Serverless

### Long-Running Processes

- Serverless workloads are designed to scale up and down according to workload.
- For workloads involving **long-running processes**, managing a traditional server environment may be:
  - Simpler
  - More cost effective

### Vendor Lock-In

- Serverless application architecture can be **vendor dependent**.
- This creates potential for **vendor lock-in**.
- Vendor dependency can particularly involve platform capabilities such as:
  - Authentication
  - Scaling
  - Monitoring
  - Configuration management

### Startup Delay

- Serverless architectures scale up and down according to workload.
- They may sometimes need to **start from zero** to serve a new request.
- For some applications, this delay has little impact.
- For applications requiring very low latency, such as **financial applications**, the delay may be unacceptable.
