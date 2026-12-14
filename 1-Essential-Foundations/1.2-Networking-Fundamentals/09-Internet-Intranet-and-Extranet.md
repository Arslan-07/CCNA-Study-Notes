# LESSON 09 — Internet, Intranet and Extranet
---

## 1. Learning Objectives

By the end of this lesson, you should be able to:

- Explain the Internet, Intranet and Extranet.
- Understand their purposes and differences.
- Identify who can access each type of network.
- Understand how organizations use these networks.
- Explain the role of firewalls, authentication, authorization and VPNs.
- Identify practical examples of Internet, Intranet and Extranet.
- Understand how access to organizational resources is controlled.

---

## 2. What Is the Internet?

The **Internet** is a worldwide network of interconnected networks. It connects computers, servers, smartphones, routers and other devices, allowing them to communicate using the TCP/IP protocol suite.

It provides access to public information, online services and communication platforms across the world.

The Internet is not owned or controlled by a single organization. It consists of interconnected networks operated by different organizations, Internet Service Providers (ISPs), businesses and other entities.

### Main Characteristics of the Internet

1. **Global Connectivity:** Connects networks and devices across different countries.
2. **Public Accessibility:** Public Internet services are generally available to anyone with a suitable connection.
3. **TCP/IP Communication:** Uses the TCP/IP protocol suite for communication.
4. **Distributed Infrastructure:** Operates through interconnected networks and systems.
5. **Multiple Services:** Supports websites, email, cloud applications, video streaming and online communication.

### Common Examples

- Visiting public websites.
- Sending and receiving emails.
- Watching online videos.
- Using cloud applications.
- Online banking.
- Downloading software updates.
- Accessing public DNS services.

### How Internet Access Works

A simplified Internet access process:

1. A user connects a computer or smartphone to a local network.
2. The local network connects to a router.
3. The router forwards traffic towards the Internet Service Provider (ISP).
4. The ISP forwards traffic through interconnected networks.
5. The request reaches the destination server.
6. The destination server sends a response back to the user.

### Simple Internet Diagram

```text
        Computer / Smartphone
                  |
                  v
             Local Router
                  |
                  v
                 ISP
                  |
                  v
        Internet Infrastructure
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Web     Email   Cloud
       Server   Server  Services
```

### Example

When you open a public website:

- Your device sends a request.
- Your router forwards the traffic.
- The ISP provides connectivity towards the destination.
- The website server processes the request.
- The response returns to your device.

**Important:** The Internet is a global network infrastructure. The World Wide Web (WWW) is one of the services that operates over the Internet. They are not the same thing.

---

## 3. What Is an Intranet?

An **Intranet** is a private network or private set of network services used within an organization.

It allows authorized employees to access internal information, applications and communication resources.

Unlike public Internet services, an Intranet is designed for an organization's internal use.

An organization may use its existing LAN and internal servers to provide Intranet services.

### Main Characteristics of an Intranet

1. **Private Access:** Designed for authorized users within an organization.
2. **Internal Communication:** Supports communication between employees and departments.
3. **Access Control:** Uses authentication and authorization to restrict access.
4. **Internal Resources:** Provides access to company applications and documents.
5. **Security:** Uses security controls to protect internal information.

### Common Examples

- Employee portals.
- Internal HR systems.
- Company policies and announcements.
- Internal file-sharing services.
- Attendance management systems.
- Internal helpdesk applications.
- Departmental databases.

### How an Intranet Works

A simplified Intranet environment:

1. An employee connects to the organization's network.
2. The employee's device receives network configuration, such as an IP address.
3. The employee accesses an internal application or server.
4. The server checks the user's identity and permissions.
5. If access is authorized, the requested internal resource becomes available.

### Simple Intranet Diagram

```text
             Company LAN
                  |
          +-------+-------+
          |       |       |
          v       v       v
        HR PC   IT PC  Admin PC
          |       |       |
          +-------+-------+
                  |
                  v
          Internal Switch
                  |
                  v
          Internal Server
                  |
          +-------+-------+
          |       |       |
          v       v       v
        HR      File    Employee
       System   Server   Portal
```

### Example

Imagine a company with three departments:

- HR department manages employee records.
- IT department manages internal systems.
- Administration department manages company policies.

Employees access these internal services through the company's Intranet, according to their assigned permissions.

**Important:** An Intranet does not necessarily mean a physically separate network. It can operate using an organization's existing LAN infrastructure, with logical separation and access restrictions.

---

## 4. What Is an Extranet?

An **Extranet** is a controlled extension of an organization's private network or internal services.

It allows selected external users, such as suppliers, customers, contractors and business partners, to access specific organizational resources.

The purpose is to support secure collaboration without providing unrestricted access to the organization's internal network.

### Main Characteristics of an Extranet

1. **Controlled External Access:** Allows selected external users to access approved resources.
2. **Authentication:** Verifies the identity of external users.
3. **Authorization:** Restricts users to permitted applications and information.
4. **Secure Communication:** May use HTTPS, VPNs and other security mechanisms.
5. **Business Collaboration:** Supports communication between an organization and external partners.

### Common Examples

- Supplier portals.
- Customer service portals.
- Business-partner document sharing.
- Contractor access to approved systems.
- Online order management systems.
- Partner inventory management portals.

### How an Extranet Works

A simplified Extranet access process:

1. An external supplier connects to the Internet.
2. The supplier opens the organization's partner portal.
3. The organization verifies the supplier's identity.
4. Access permissions are checked.
5. The supplier receives access only to approved resources.
6. Security controls monitor and restrict access.

### Simple Extranet Diagram

```text
       External Supplier
                |
                v
             Internet
                |
                v
        Firewall / Security
                |
                v
       Extranet Access Portal
                |
                v
       Authentication System
                |
                v
        Authorized Resources
                |
        +-------+-------+
        |               |
        v               v
   Order System    Document Portal
```

### Example

A manufacturing company works with several suppliers.

The suppliers need to:

- Check purchase orders.
- View delivery schedules.
- Upload invoices.
- Check order status.

The company provides a secure supplier portal. Each supplier can access only its approved information.

**Important:** An Extranet does not give external users unrestricted access to the organization's Intranet.

---

## 5. Internet vs Intranet vs Extranet

The main difference between these three concepts is their purpose, scope and access permissions.

### Comparison Table

| Feature | Internet | Intranet | Extranet |
|---|---|---|---|
| Scope | Worldwide | Organization | Organization and selected external users |
| Access | Generally public | Authorized internal users | Approved internal and external users |
| Purpose | Global communication and services | Internal communication and resources | Controlled business collaboration |
| Ownership | No single owner | Managed by an organization | Managed by an organization |
| Security | Depends on individual services and networks | Organization-controlled security | Controlled external access |
| Example | Public website | Employee portal | Supplier portal |

### Simple Difference

- **Internet:** Public global connectivity.
- **Intranet:** Private organizational resources.
- **Extranet:** Selected external users can access approved organizational resources.

### Easy Way to Remember

```text
INTERNET
    |
    +-- Global Public Access
    |
    v

INTRANET
    |
    +-- Internal Authorized Access
    |
    v

EXTRANET
    |
    +-- Selected External Access
```

This is a conceptual comparison, not a physical network hierarchy.

---

## 6. Important Networking and Security Concepts

Internet, Intranet and Extranet environments use different networking and security technologies to control communication and access.

### 6.1 Authentication

Authentication is the process of verifying a user's identity.

It answers:

**Who are you?**

Common authentication methods:

- Username and password.
- Multi-Factor Authentication (MFA).
- Security keys.
- Digital certificates.
- Biometric authentication.

**Example:** An employee enters a username and password to access the company portal.

### 6.2 Authorization

Authorization determines which resources an authenticated user is allowed to access.

It answers:

**What are you allowed to access?**

**Example:**

- HR employees can access employee records.
- IT employees can access network management systems.
- Suppliers can access their own purchase orders.

Authentication verifies identity; authorization determines permissions.

### 6.3 Firewall

A firewall monitors and controls network traffic according to configured security rules.

It can help protect internal resources from unauthorized communication.

Common firewall functions include:

- Allowing approved traffic.
- Blocking unauthorized traffic.
- Filtering traffic using IP addresses and ports.
- Applying network security policies.
- Logging selected network activity.

**Example:** A company firewall allows HTTPS access to its public portal while restricting direct access to internal servers.

### 6.4 VPN (Virtual Private Network)

A VPN creates a protected communication tunnel over an existing network, such as the Internet.

Organizations commonly use VPNs to provide secure remote access to internal resources.

Common VPN types include:

- Remote-access VPN.
- Site-to-site VPN.

**Example:** An employee working from home connects to the company's VPN to access approved internal applications.

**Important:** A VPN provides a protected communication path, but it does not automatically grant permission to every internal resource. Authentication and authorization are still required.

### 6.5 Access Control

Access control determines which users or systems can access particular resources.

Organizations may use:

- Role-Based Access Control (RBAC).
- Access Control Lists (ACLs).
- User permissions.
- Network segmentation.
- Firewall policies.

**Example:** A supplier account may be allowed to access an order-management portal but blocked from accessing the HR database.

### 6.6 Network Segmentation

Network segmentation divides a network into smaller logical or physical sections.

Organizations may use VLANs, subnets and firewall rules to separate departments and restrict unnecessary communication.

**Example:**

- VLAN 10: HR Department.
- VLAN 20: IT Department.
- VLAN 30: Administration.
- VLAN 40: Guest Network.

Segmentation can help limit access between different parts of the network.

---

## 7. Real-World Company Network Example

Imagine a company with employees, customers and suppliers.

The company provides three types of services:

### Internet

The company operates a public website.

Anyone with Internet access can visit it to view:

- Company information.
- Products and services.
- Contact details.
- Public announcements.

### Intranet

Employees use internal systems for:

- HR information.
- Internal documents.
- Company policies.
- Departmental communication.

Access is restricted to authorized employees.

### Extranet

Approved suppliers use a partner portal to:

- View purchase orders.
- Upload invoices.
- Check delivery schedules.
- Communicate with the company.

Each supplier can access only the resources assigned to its account.

### Complete Conceptual Diagram

```text
                  INTERNET
                      |
          +-----------+-----------+
          |                       |
          v                       v
     Public Users           External Partners
          |                       |
          v                       v
    Public Website         Security Gateway
                                  |
                                  v
                           Extranet Portal
                                  |
                                  v
                          Approved Resources


             INTERNAL COMPANY NETWORK
                         |
                  Internal Firewall
                         |
                  Internal Switch
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
            HR          IT         Admin
             |           |           |
             +-----------+-----------+
                         |
                         v
                  Intranet Services
```

**Note:** This diagram represents logical access and services. Actual company network designs may use separate DMZs, VLANs, firewalls, reverse proxies and identity systems.

---

## 8. Practical Networking Scenario

Consider an employee working from home who needs to access the company's internal HR portal.

### Situation

- The employee has a laptop.
- The laptop connects to the Internet through a home router.
- The company provides remote-access VPN.
- The HR portal is an internal resource.

### Communication Process

1. The employee connects the laptop to the home network.
2. The laptop obtains its network configuration.
3. The employee establishes a VPN connection to the company.
4. The VPN gateway verifies the employee's identity.
5. The company applies the employee's access permissions.
6. The employee opens the HR portal.
7. The company allows access if the employee is authorized.

### Important Questions

- Does the employee need Internet access first? Yes, to reach the remote VPN gateway.
- Does VPN automatically provide access to every company resource? No.
- Why is authentication required? To verify the employee's identity.
- Why is authorization required? To restrict access to approved resources.

---

## 9. Quick Revision

| Concept | Explanation |
|---|---|
| Internet | Worldwide network of interconnected networks |
| Intranet | Private organizational network and internal services |
| Extranet | Controlled access to selected organizational resources for external users |
| ISP | Internet Service Provider |
| Authentication | Verifies user identity |
| Authorization | Determines access permissions |
| Firewall | Controls network traffic using security rules |
| VPN | Creates a protected communication tunnel |
| ACL | Defines permitted or restricted access |
| VLAN | Provides logical network segmentation |
| RBAC | Assigns permissions according to user roles |

---

## 10. Knowledge Check

1. What is the Internet?
2. What is the difference between the Internet and the World Wide Web?
3. What is an Intranet?
4. Why do organizations use Intranets?
5. What is an Extranet?
6. Can an external supplier access every internal company resource through an Extranet?
7. What is the difference between authentication and authorization?
8. What is the role of a firewall?
9. Why might an organization use a VPN?
10. What is the purpose of network segmentation?
11. How can VLANs help separate departments?
12. What is the main difference between Internet, Intranet and Extranet?

---

## 11. Learning Method

**Learn → Understand → Verify → Troubleshoot → Document → Publish**

First understand the purpose and access differences of the three network environments.

Then connect these concepts with real organizational network designs, including firewalls, VPNs, VLANs and access-control policies.

---

**Previous Lesson:** [08 — TCP vs UDP](08-TCP-vs-UDP-Deep-Understanding-Headers-Ports-and-Practical-Examples.md)

**Next Lesson:** [10 — Client-Server and Peer-to-Peer Network Models](10-Client-Server-and-Peer-to-Peer-Network-Models.md)
