
# LESSON 09 — Internet, Intranet and Extranet

**Section:** Networking-Fundamentals

---

## 1. Learning Objectives

By the end of this lesson, you should be able to:

- Explain the Internet, Intranet and Extranet.
- Understand their purposes, scope and access differences.
- Identify who can access each environment.
- Explain how organizations use these environments.
- Understand authentication, authorization and access control.
- Explain the roles of firewalls, VPNs and network segmentation.
- Relate these concepts to real-world company network designs.

---

## 2. What Is the Internet?

The **Internet** is a worldwide system of interconnected networks that allows computers, servers, smartphones, routers and other devices to communicate.

It uses the TCP/IP protocol suite to exchange data between networks.

The Internet provides access to public information, online services and communication platforms. It is not owned or controlled by a single organization. Instead, it consists of networks operated by Internet Service Providers (ISPs), businesses, governments, educational institutions and other organizations.

### Main Characteristics

1. **Global Connectivity:** Connects networks and devices across the world.
2. **Public Accessibility:** Public Internet services are generally available to anyone with a suitable connection.
3. **TCP/IP Communication:** Uses the TCP/IP protocol suite for communication.
4. **Distributed Infrastructure:** Operates through interconnected networks and routing systems.
5. **Multiple Services:** Supports websites, email, cloud applications, video streaming and online communication.

### Common Examples

- Visiting public websites.
- Sending and receiving emails.
- Watching online videos.
- Using cloud applications.
- Accessing online banking.
- Downloading software updates.
- Using public DNS services.

### How Internet Access Works

A simplified Internet access process:

1. A user connects a computer or smartphone to a local network.
2. The device communicates through the local network and its router.
3. The router forwards traffic towards the Internet Service Provider (ISP).
4. The ISP forwards traffic through interconnected networks.
5. Routers forward packets towards the destination network.
6. The destination server processes the request and sends a response.
7. The response travels back through the network to the user's device.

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

- Your device generates a request.
- Your router forwards the traffic towards the ISP.
- The ISP provides connectivity to other networks.
- Internet routers forward packets towards the destination.
- The website server processes the request.
- The response returns to your device.

**Important: Internet vs World Wide Web**

The Internet and the World Wide Web (WWW) are not the same thing.

- **Internet:** The global infrastructure of interconnected networks.
- **World Wide Web:** A service that operates over the Internet and provides access to websites and web pages.

Email, online gaming and other services also use the Internet without being part of the World Wide Web.

---

## 3. What Is an Intranet?

An **Intranet** is a private network environment or collection of private network services used within an organization.

It allows authorized employees to access internal information, applications, documents and communication resources.

Unlike public Internet services, an Intranet is designed for an organization's internal requirements.

An organization may use its existing LAN infrastructure, internal servers, identity systems and security policies to provide Intranet services.

### Main Characteristics

1. **Private Access:** Designed for authorized users.
2. **Internal Communication:** Supports communication between employees and departments.
3. **Access Control:** Uses authentication and authorization to restrict access.
4. **Internal Resources:** Provides access to company applications, documents and databases.
5. **Security Controls:** Uses policies and technologies to protect internal information.

### Common Examples

- Employee portals.
- Internal HR systems.
- Company policies and announcements.
- Internal file-sharing services.
- Attendance management systems.
- Internal helpdesk applications.
- Departmental databases.

### How an Intranet Works

A simplified Intranet access process:

1. An employee connects to the organization's network.
2. The employee's device receives network configuration, such as an IP address.
3. The employee accesses an internal application or server.
4. The application or identity system verifies the user's identity.
5. The system checks the user's permissions.
6. If access is authorized, the requested resource becomes available.

### Simple Intranet Diagram

```text
                 Company LAN
                      |
              Internal Switch
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        HR PC       IT PC     Admin PC
          |           |           |
          +-----------+-----------+
                      |
                      v
              Internal Services
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       HR System  File Server  Employee
                               Portal
```

### Example

Imagine a company with three departments:

- **HR:** Manages employee records.
- **IT:** Manages internal systems and technical resources.
- **Administration:** Manages company policies and administrative documents.

Employees access these services through the organization's Intranet, according to their assigned permissions.

For example, an HR employee may be permitted to access employee records, while an ordinary employee may only be allowed to view their own information.

**Important:** An Intranet does not necessarily require a physically separate network. It can use an organization's existing LAN infrastructure with logical separation, identity controls and security restrictions.

---

## 4. What Is an Extranet?

An **Extranet** is a controlled environment that allows selected external users to access specific organizational resources.

These external users may include:

- Suppliers.
- Customers.
- Contractors.
- Business partners.
- Authorized service providers.

The purpose is to support secure collaboration without providing unrestricted access to the organization's internal network.

An Extranet may be implemented through a secure web portal, a controlled application, a VPN connection or a combination of these technologies.

### Main Characteristics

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
4. The application checks the supplier's permissions.
5. The supplier receives access to approved resources.
6. Security controls restrict access to other organizational resources.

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
        Authorization Check
                |
                v
        Approved Resources
                |
        +-------+-------+
        |               |
        v               v
   Order System   Document Portal
```

### Example

A manufacturing company works with several suppliers.

Suppliers need to:

- Check purchase orders.
- View delivery schedules.
- Upload invoices.
- Check order status.

The company provides a secure supplier portal. Each supplier can access only the information assigned to its account.

For example, Supplier A should not be able to view Supplier B's purchase orders.

**Important:** An Extranet does not give external users unrestricted access to an organization's Intranet. Access should be limited to approved resources.

---

## 5. Internet vs Intranet vs Extranet

The main difference between these three environments is their purpose, scope and access permissions.

### Comparison Table

| Feature | Internet | Intranet | Extranet |
|---|---|---|---|
| Scope | Worldwide | Organization | Organization and selected external users |
| Access | Generally public | Authorized internal users | Approved internal and external users |
| Purpose | Global communication and services | Internal communication and resources | Controlled business collaboration |
| Management | Multiple network operators | Managed by an organization | Managed by an organization |
| Security | Depends on individual networks and services | Organization-controlled security | Controlled external access |
| Example | Public website | Employee portal | Supplier portal |

### Simple Difference

- **Internet:** Public global connectivity.
- **Intranet:** Private organizational resources.
- **Extranet:** Selected external users can access approved organizational resources.

### Easy Way to Remember

```text
INTERNET
   |
   +-- Global Public Services
   |
   v

INTRANET
   |
   +-- Internal Authorized Resources
   |
   v

EXTRANET
   |
   +-- Selected External Access
```

This is a conceptual comparison, not a physical network hierarchy. An Extranet does not have to be a separate physical network connected in a particular order to an Intranet.

---

## 6. Important Networking and Security Concepts

Internet, Intranet and Extranet environments use networking and security technologies to control communication and access.

### 6.1 Authentication

**Authentication** is the process of verifying a user's identity.

It answers:

**Who are you?**

Common authentication methods include:

- Username and password.
- Multi-Factor Authentication (MFA).
- Security keys.
- Digital certificates.
- Biometric authentication.

**Example:**

An employee enters a username and password to access the company portal. The organization may also require a second authentication factor.

### 6.2 Authorization

**Authorization** determines which resources an authenticated user is allowed to access.

It answers:

**What are you allowed to access?**

**Example:**

- HR employees can access authorized employee records.
- IT employees can access approved network management systems.
- Suppliers can access their own purchase orders.

**Key Difference:**

- Authentication verifies identity.
- Authorization determines permissions.

A user may successfully authenticate but still be denied access to a particular resource because they do not have the required permissions.

### 6.3 Firewall

A **firewall** monitors and controls network traffic according to configured security rules.

It helps protect networks and resources by allowing approved communication and restricting unauthorized traffic.

Common firewall functions include:

- Allowing approved traffic.
- Blocking unauthorized traffic.
- Filtering traffic using IP addresses and ports.
- Applying network security policies.
- Logging selected network activity.
- Controlling communication between network segments.

**Example:**

A company firewall allows HTTPS traffic to a public web portal while restricting direct connections from the Internet to internal employee systems.

**Important:** A firewall is not a replacement for authentication, authorization or secure application design. These controls work together.

### 6.4 VPN (Virtual Private Network)

A **Virtual Private Network (VPN)** creates a protected communication tunnel over an existing network, such as the Internet.

Organizations commonly use VPNs to provide secure remote access or connect different office networks.

Common VPN types include:

1. **Remote-Access VPN:** Connects an individual remote user to an organization's network.
2. **Site-to-Site VPN:** Connects two or more networks, such as branch offices.

**Example:**

An employee working from home connects to the company's remote-access VPN to reach approved internal applications.

**Important:** A VPN provides a protected communication path, but it does not automatically grant permission to every internal resource. Authentication and authorization are still required.

### 6.5 Access Control

**Access control** determines which users or systems can access particular resources and what actions they can perform.

Organizations may use:

- Role-Based Access Control (RBAC).
- Access Control Lists (ACLs).
- User and group permissions.
- Firewall policies.
- Network segmentation.
- Application-level permissions.

**Example:**

A supplier account may be allowed to access an order-management portal but blocked from accessing the HR database.

### 6.6 Network Segmentation

**Network segmentation** divides a network into smaller logical or physical sections.

Organizations may use VLANs, subnets and firewall rules to separate departments and control unnecessary communication.

**Example:**

| VLAN | Department |
|---|---|
| VLAN 10 | HR |
| VLAN 20 | IT |
| VLAN 30 | Administration |
| VLAN 40 | Guest Network |

Segmentation can reduce unnecessary communication between network areas and help limit the impact of security incidents.

**Important:** Creating VLANs separates Layer 2 broadcast domains, but it does not automatically guarantee complete security between departments. Inter-VLAN routing, ACLs and firewall policies may be needed to control communication between them.

---

## 7. Real-World Company Network Example

Imagine a company with employees, customers and suppliers.

The company provides three types of services.

### Internet

The company operates a public website.

Anyone with Internet access can visit it to view:

- Company information.
- Products and services.
- Contact details.
- Public announcements.

The public website is intended for general users.

### Intranet

Employees use internal systems for:

- HR information.
- Internal documents.
- Company policies.
- Departmental communication.
- Internal applications.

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
              +------------+------------+
              |                         |
              v                         v
         Public Users             External Partners
              |                         |
              v                         v
        Public Website             Security Gateway
                                        |
                                        v
                                 Extranet Portal
                                        |
                                        v
                                Access Permissions
                                        |
                                        v
                                 Approved Resources


             INTERNAL COMPANY NETWORK
                           |
                    Internal Firewall
                           |
                    Internal Switch
                           |
              +------------+------------+
              |            |            |
              v            v            v
             HR            IT         Admin
              |            |            |
              +------------+------------+
                           |
                           v
                    Intranet Services
```

**Note:** This diagram represents logical access and services, not a complete physical network design.

Real company networks may use:

- DMZs for public-facing services.
- VLANs for network segmentation.
- Firewalls between security zones.
- Reverse proxies for controlled access to web applications.
- Identity and access management systems.
- VPN gateways for remote connectivity.

A public-facing portal should be designed so that external users cannot directly access unrestricted internal systems.

---

## 8. Practical Networking Scenario

Consider an employee working from home who needs to access the company's internal HR portal.

### Situation

- The employee has a laptop.
- The laptop connects to the Internet through a home router.
- The company provides remote-access VPN.
- The HR portal is an internal resource.
- The employee has permission to access the HR portal.

### Communication Process

1. The employee connects the laptop to the home network.
2. The laptop obtains its network configuration.
3. The employee establishes a VPN connection to the company's VPN gateway.
4. The VPN gateway verifies the employee's identity.
5. The company applies the employee's access permissions.
6. The employee opens the HR portal.
7. The company allows access if the employee is authorized.

### Important Questions

**Q1. Does the employee need Internet access first?**

Yes. The employee needs Internet connectivity to reach the organization's remote VPN gateway.

**Q2. Does VPN automatically provide access to every company resource?**

No. Access depends on the organization's security policies and the employee's permissions.

**Q3. Why is authentication required?**

To verify the employee's identity.

**Q4. Why is authorization required?**

To restrict the employee to approved resources.

**Q5. What happens if the employee has a valid VPN connection but no HR portal permission?**

The employee may successfully connect to the VPN but still be denied access to the HR portal.

---

## 9. Quick Revision

| Concept | Explanation |
|---|---|
| Internet | Worldwide network of interconnected networks |
| Intranet | Private organizational network environment and internal services |
| Extranet | Controlled access to selected organizational resources for external users |
| ISP | Internet Service Provider |
| Authentication | Verifies user identity |
| Authorization | Determines access permissions |
| Firewall | Controls network traffic using security rules |
| VPN | Creates a protected communication tunnel |
| ACL | Defines permitted or restricted access |
| VLAN | Creates a separate Layer 2 broadcast domain |
| RBAC | Assigns permissions according to user roles |
| Network Segmentation | Divides a network into smaller logical or physical sections |
| DMZ | A separate security zone commonly used for public-facing services |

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
12. Does creating VLANs automatically prevent all communication between departments?
13. What is the difference between a remote-access VPN and a site-to-site VPN?
14. Why might an organization use a DMZ for public-facing services?

---

## 11. Learning Method

**Learn → Understand → Configure → Verify → Troubleshoot → Document → Publish**

First, understand the purpose and access differences of the Internet, Intranet and Extranet.

Then connect these concepts with real organizational network designs, including:

- Internal and external access.
- Firewalls and security zones.
- VPN connectivity.
- VLANs and network segmentation.
- Authentication and authorization.

Use practical network scenarios to understand how an organization protects internal resources while providing controlled access to employees and external partners.

---

**Previous Lesson:** [Lesson 08 — TCP vs UDP](08-TCP-vs-UDP-Deep-Understanding-Headers-Ports-and-Practical-Examples.md)

**Next Lesson:** [Lesson 10 — Client-Server and Peer-to-Peer Network Models](10-Client-Server-and-Peer-to-Peer-Network-Models.md)
