
# LESSON 10 — Client-Server and Peer-to-Peer Network Models

**Section:** Networking-Fundamentals

---

## 1. Learning Objectives

After completing this lesson, you will be able to:

- Define a client, server and peer.
- Explain the client-server network model.
- Explain the peer-to-peer (P2P) network model.
- Understand request-response communication.
- Compare centralized and decentralized resource sharing.
- Identify advantages, limitations and real-world applications.
- Understand hybrid network models.
- Identify basic security and management considerations.

---

## 2. What Is a Network Model?

A **network model** describes how devices or applications communicate and how resources and services are shared across a network.

Two common resource-sharing models are:

1. **Client-Server Model**
2. **Peer-to-Peer (P2P) Model**

These models describe the roles devices or applications perform during communication. They are not physical network topologies.

Either model can operate over a LAN, WAN or the Internet.

### Important Concept

A network device can perform different roles depending on the application.

For example:

- A computer requesting a file from a file server acts as a client.
- The same computer can share a folder with another computer and act as a server for that file-sharing service.
- In a P2P application, a device may request data from one peer and provide data to another.

Therefore, client, server and peer describe communication roles rather than permanent device identities.

---

## 3. Understanding Client and Server

### 3.1 Client

A **client** is a device or software application that requests a service or resource from another device or application.

Examples:

- A web browser requesting a website.
- A computer accessing files from a file server.
- An email application retrieving messages.
- A network device requesting IP configuration from a DHCP server.
- A computer querying a DNS server to resolve a domain name.

A client usually initiates communication by sending a request to a service.

### 3.2 Server

A **server** is a device or software application that provides services or resources to clients.

Examples:

- A web server hosting websites.
- A file server storing shared files.
- A mail server handling email services.
- A DNS server resolving domain names.
- A DHCP server providing IP configuration to network clients.

A server receives requests, processes them and provides responses or services.

### Important: Server Hardware vs Server Software

A server does not have to be a large, dedicated physical computer.

The term server can refer to:

- **Server hardware:** A physical computer that runs server workloads.
- **Server software:** An application or service that provides resources to clients.
- **Virtual server:** A server operating inside a virtual machine.
- **Cloud server:** Computing resources provided through a cloud platform.

For example, a web server application can run on physical hardware, a virtual machine or cloud infrastructure.

The service it provides determines its server role.

---

## 4. Client-Server Network Model

In the **client-server model**, one or more servers provide services, and clients request those services.

The server generally waits for incoming requests, processes them and sends responses.

Multiple clients can communicate with the same server, depending on the server's capacity and configuration.

### Basic Communication Process

1. The client initiates a request.
2. The request travels across the network towards the server.
3. The server receives the request.
4. The server processes the request according to the requested service.
5. The server sends a response.
6. The client receives and uses the response.

This communication pattern is commonly called the **request-response model**.

### Simple Diagram

```text
              REQUEST
    +------------------------>
    |                        
+---------+            +-----------+
| Client  |            |  Server   |
|         |            |           |
| Browser |            | Website   |
+---------+            +-----------+
    |                        |
    +<-----------------------+
              RESPONSE
```

### Example: Opening a Website

When a user enters a website address in a browser:

1. The browser acts as a client.
2. The device uses DNS resolution when necessary to locate the website's destination.
3. The browser establishes communication with the web service.
4. It sends an HTTP or HTTPS request.
5. The web server or application processes the request.
6. The server returns the requested content or an appropriate response.
7. The browser processes and displays the received content.

**Important:** The browser is the client, while the web service is provided by the server. DNS resolution is a separate client-server service that may be involved before the browser reaches the website.

### Common Client-Server Examples

| Client | Server | Service |
|---|---|---|
| Web browser | Web server | Website access |
| File explorer | File server | Shared file access |
| Email application | Mail server | Email services |
| Network device | DHCP server | IP configuration |
| Computer or application | DNS server | Name resolution |
| Database application | Database server | Database access |

---

## 5. Advantages of the Client-Server Model

### 5.1 Centralized Management

Resources and services can be managed from central servers.

Administrators can manage users, applications and shared resources more consistently.

### 5.2 Centralized Security Administration

Access policies and permissions can be applied through centralized systems.

This makes it easier to manage access to important organizational resources.

### 5.3 Centralized Data Management

Important data can be stored on managed servers.

Organizations can apply backup, recovery and data-management policies more consistently.

### 5.4 Scalability

Server resources can be upgraded or expanded as demand increases.

Organizations may also use additional servers, load balancing and distributed infrastructure to handle larger workloads.

### 5.5 Easier Administration

User accounts, application services, updates and monitoring can be managed through centralized administration systems.

---

## 6. Limitations of the Client-Server Model

### 6.1 Server Dependency

If an essential server fails, clients may lose access to the service it provides.

### 6.2 Infrastructure Cost

Server hardware, software, licensing, maintenance and infrastructure may increase operational costs.

### 6.3 Administration Requirements

Skilled administrators may be required to manage, maintain and secure server infrastructure.

### 6.4 Performance Bottlenecks

A server may become overloaded when too many clients request services simultaneously.

### 6.5 Network Dependency

Clients generally need network connectivity to access services hosted on remote servers.

### Reducing These Risks

Organizations may use:

- Server redundancy.
- Regular backups.
- Load balancing.
- Monitoring and alerting.
- Disaster recovery planning.
- High-availability configurations.

These measures improve service availability but do not guarantee that failures can never occur.

---

## 7. Peer-to-Peer (P2P) Network Model

In a **Peer-to-Peer (P2P) network model**, participating devices called peers can share resources directly with one another.

A peer can act as both:

- A requester of resources.
- A provider of resources.

Unlike a traditional centralized client-server arrangement, resource sharing does not have to depend on one dedicated central server.

### Simple Diagram

```text
          +---------+
          | Peer A  |
          +---------+
             / \
            /   \
           /     \
  +---------+   +---------+
  | Peer B  |---| Peer C  |
  +---------+   +---------+
```

Each peer may share files, storage, processing capacity or other resources with other peers, depending on the application's design.

### How P2P Communication Works

1. A peer identifies another peer or a shared resource.
2. It establishes communication with that peer.
3. The peers exchange data or resources directly.
4. Either peer may request or provide resources during communication.

### Examples of P2P Use

- Direct file sharing between computers on a small network.
- Peer-to-peer file distribution systems.
- Some decentralized communication and collaboration applications.
- Distributed systems where participating devices contribute resources.

### Important: P2P Does Not Always Mean Completely Serverless

Many modern P2P applications use a hybrid design.

They may use centralized services for:

- Peer discovery.
- Authentication.
- User account management.
- Coordination.

After peers discover one another, some data may be transferred directly between participating devices.

Therefore, a P2P application can use central services without making all communication dependent on a central resource server.

---

## 8. Advantages of the P2P Model

### 8.1 Simple Setup

Small P2P networks can be relatively easy to establish without deploying a dedicated central server.

### 8.2 Direct Resource Sharing

Devices can share files and other resources directly with one another.

### 8.3 Lower Initial Infrastructure Cost

A dedicated central server may not be necessary for small resource-sharing environments.

### 8.4 Distributed Participation

Multiple peers can contribute storage, processing capacity or data transfer resources.

### 8.5 Distributed Resource Availability

Some P2P systems can continue providing a resource through other participating peers if one peer disconnects.

This depends on whether the resource is available from other peers.

---

## 9. Limitations of the P2P Model

### 9.1 Decentralized Management

Managing users, devices and shared resources consistently can be difficult.

### 9.2 Security Challenges

Applying uniform security policies across multiple independently managed peers may be harder.

### 9.3 Backup Challenges

Data may be stored across different devices without centralized backup and recovery management.

### 9.4 Resource Availability

A resource may become unavailable when the peer hosting it disconnects, especially if no other peer has a copy.

### 9.5 Performance Variation

Resource availability and transfer speed can depend on participating peers, their capabilities and network conditions.

**Important:** P2P is not automatically insecure. Its security depends on application design, configuration, software updates and the controls used.

---

## 10. Client-Server vs Peer-to-Peer

The main difference is how resources are provided, shared and managed.

### Comparison Table

| Feature | Client-Server | Peer-to-Peer |
|---|---|---|
| Main roles | Clients request; servers provide | Peers can request and provide |
| Management | Usually centralized | Usually decentralized |
| Resource location | Commonly on servers | Distributed across peers |
| Security administration | Can be centrally managed | Can be harder to manage consistently |
| Initial infrastructure | May require server infrastructure | Often lower for small networks |
| Scalability | Can scale with suitable server infrastructure | Depends on P2P design and participating peers |
| Failure impact | Server failure may interrupt its services | Peer failure may affect resources hosted by that peer |
| Common use | Websites, enterprise services, file servers | Direct sharing and distributed applications |

### Key Difference

- **Client-Server:** Resources and services are commonly provided by centralized servers.
- **Peer-to-Peer:** Participating devices can provide and request resources directly.

Neither model is universally better. The appropriate design depends on the network's requirements.

---

## 11. Hybrid Network Model

A **hybrid network model** combines elements of client-server and peer-to-peer communication.

A central service may coordinate communication while participating devices exchange some data directly.

### Example

Consider a file-sharing application:

1. A user signs in to a central service.
2. The central service helps identify available peers.
3. The participating devices establish communication.
4. The peers exchange data directly when supported.
5. The central service may continue handling account management or coordination.

### Simple Diagram

```text
             Central Server
             /           \
            /             \
           v               v
        Peer A <--------> Peer B
           \               /
            \             /
             <---------->

       Central coordination
       + Direct peer exchange
```

### Why Use a Hybrid Model?

A hybrid design can combine:

- Centralized account management.
- Centralized coordination.
- Direct peer-to-peer data exchange.
- Distributed resource sharing.

Hybrid designs are common because many applications need both centralized management and distributed communication.

---

## 12. Security and Management Considerations

Both models require appropriate security and management controls.

### 12.1 Client-Server Security

Common controls include:

- User authentication.
- Role-based access control.
- Firewall policies.
- Regular software updates.
- Centralized logging and monitoring.
- Data backups.
- Encryption for data in transit.

Centralized management can make it easier to apply consistent policies, but servers still require proper configuration and maintenance.

### 12.2 P2P Security

Common controls include:

- Sharing only trusted files and resources.
- Using updated software.
- Restricting access to shared folders.
- Applying host-based firewalls.
- Using authentication and encryption where supported.
- Monitoring peer activity.
- Avoiding unknown or untrusted peers.

### Important Security Principle

A decentralized network does not remove the need for security.

Every participating device can introduce security risks if it is poorly configured, compromised or running outdated software.

For a deeper understanding of authentication, authorization, firewalls, VPNs and network segmentation, refer to **Lesson 09 — Internet, Intranet and Extranet**.

---

## 13. Real-World Scenarios

### Scenario A: Office File Server

An organization stores shared documents on a central file server.

Employees access documents from their computers using authorized accounts.

**Model:** Client-Server

**Reason:** A central server provides the shared file service to multiple clients.

### Scenario B: Direct File Sharing

Two computers on a small local network share files directly with each other without relying on a dedicated central file server.

**Model:** Peer-to-Peer

**Reason:** Both computers can provide and request shared resources.

### Scenario C: Online Application with Direct Data Exchange

An application uses a central service for account management and peer discovery, but participating devices exchange some data directly.

**Model:** Hybrid

**Reason:** The application combines centralized coordination with peer-to-peer communication.

### Scenario D: Company Website

A user opens a company website through a browser.

The browser sends requests to the website's server, which returns the requested content.

**Model:** Client-Server

**Reason:** The browser requests a service provided by a web server.

---

## 14. Practical Understanding

Use the following questions to identify the communication model in a network scenario.

| Question | What to Identify |
|---|---|
| Who initiates the request? | Client or requesting peer |
| Who provides the resource? | Server or providing peer |
| Where are resources managed? | Central server or distributed peers |
| Can a device provide and request resources? | Whether it acts as a peer |
| Is a central service coordinating communication? | Whether the design may be hybrid |

### Conceptual Exercise

Consider three computers:

- PC-A shares a folder with PC-B.
- PC-B accesses the shared folder.
- PC-C shares another folder with both PC-A and PC-B.

Identify:

1. Which devices are requesting resources?
2. Which devices are providing resources?
3. Can one device perform both roles?
4. Does the scenario require a dedicated central file server?

**Expected understanding:** A device can request resources from another device while also providing its own resources. This is a basic peer-to-peer resource-sharing arrangement.

---

## 15. Important Points to Remember

- A client requests a service or resource.
- A server provides a service or resource.
- A server is a role performed by software or a system, not necessarily a specific type of physical machine.
- A peer can act as both a requester and a provider.
- Client-server and P2P describe communication and resource-sharing models, not physical network topologies.
- One device can perform different roles in different applications.
- P2P applications may still use central services for coordination.
- Hybrid models combine centralized services with distributed communication.
- Both models require suitable security, monitoring and management.

---

## 16. Knowledge Check

1. What is a client in a network?
2. What is a server?
3. Describe the basic request-response process in a client-server model.
4. Give three examples of client-server services.
5. What does P2P stand for?
6. How can a peer act as both a requester and a provider?
7. Mention two advantages of the client-server model.
8. Mention two limitations of the P2P model.
9. What is a hybrid network model?
10. Are client-server and P2P physical network topologies? Explain briefly.
11. Can a single computer act as both a client and a server?
12. Why do some P2P applications use central coordination services?

---

## 17. Summary

The **client-server model** uses servers to provide services and clients to request them. It supports centralized administration, security management and data management.

The **peer-to-peer model** allows participating devices to share resources directly. Peers can act as both requesters and providers.

The **hybrid model** combines centralized coordination with distributed peer communication.

All three approaches are useful in different situations. The appropriate design depends on network size, management requirements, security needs, cost and the services being provided.

---

**Previous Lesson:** [Lesson 09 — Internet, Intranet and Extranet](09-Internet-Intranet-and-Extranet.md)

**Next Lesson:** [Lesson 11 — Encapsulation and Decapsulation](11-Encapsulation-and-Decapsulation.md)
