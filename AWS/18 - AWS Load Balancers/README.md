# AWS Zero to Hero – Day 18 : AWS Load Balancers

## Introduction

In Day 18 of the AWS Zero to Hero series, I learned about **AWS Load Balancers** and the three main types:

1. Application Load Balancer (ALB)
2. Network Load Balancer (NLB)
3. Gateway Load Balancer (GWLB)

I also learned about the OSI model and how network traffic travels from a client to a server.

Understanding these concepts helps me decide which load balancer to use based on the application requirements.

## 1. What Is a Load Balancer?

A load balancer distributes incoming traffic across multiple servers or targets.

Let's understand with an example.

Suppose I developed a game application and deployed it on a single EC2 instance.

Initially, only five users access my application. The instance can handle these requests without any problem.

But after some time, the application becomes popular and hundreds of users start accessing it.

Now, a single EC2 instance may not be able to handle all the incoming requests.

Users may experience:

- Slow application performance.
- Increased response time.
- Application downtime.
- Poor user experience.

### How Does a Load Balancer Solve This Problem?

Instead of running the application on one EC2 instance, I can create multiple EC2 instances and deploy the same application on each instance.

Then I place a load balancer in front of these instances.

The architecture looks like this:

```text
              Users
                |
                |
          Load Balancer
                |
        -----------------
        |       |       |
       EC2     EC2     EC2
      Server  Server  Server
        1       2       3
```

Now, users send their requests to the load balancer instead of directly accessing individual EC2 instances.

The load balancer distributes the incoming traffic across the available instances.

### Example: Round Robin

Suppose 100 requests arrive and three EC2 instances have similar specifications.

A basic distribution could look like this:

| EC2 Instance | Requests |
|---|---:|
| EC2 Instance 1 | 33 |
| EC2 Instance 2 | 33 |
| EC2 Instance 3 | 34 |

This is an illustration of distributing requests across servers.

Other load-balancing techniques include:

- Round Robin
- Weighted or ratio-based distribution
- Least connections
- IP-based routing

The exact techniques available depend on the load balancer.

### Benefits of Load Balancing

- Distributes incoming traffic.
- Improves application availability.
- Helps handle increased traffic.
- Reduces the load on individual servers.
- Improves application scalability.
- Helps provide a better user experience.

## 2. Understanding the OSI Model

Before understanding ALB and NLB, I need to understand the seven layers of the OSI model.

The OSI model explains how network communication takes place between two systems.

There are seven layers:

| Layer | Name | Main Responsibility |
|---|---|---|
| Layer 7 | Application | Application-level protocols such as HTTP and FTP |
| Layer 6 | Presentation | Data encoding, formatting and encryption |
| Layer 5 | Session | Establishing and managing communication sessions |
| Layer 4 | Transport | TCP/UDP communication and segmentation |
| Layer 3 | Network | IP addressing and routing |
| Layer 2 | Data Link | Frames and communication within a local network |
| Layer 1 | Physical | Physical transmission through cables and signals |

Let's understand each layer using a simple example.

Suppose I open Google Chrome and access LinkedIn.

My request travels through the network layers before reaching the destination server.

### Layer 7 – Application Layer

This is where application-level protocols are used.

Examples:

- HTTP
- HTTPS
- FTP
- SFTP

When I open a website in a browser, the browser creates an HTTP or HTTPS request.

### Layer 6 – Presentation Layer

This layer handles data representation.

It deals with:

- Data encoding.
- Data formatting.
- Encryption and decryption.

For example, TLS is used to secure communication.

### Layer 5 – Session Layer

This layer deals with establishing, managing and terminating communication sessions.

It helps manage the communication between systems.

### Layer 4 – Transport Layer

This layer is responsible for end-to-end transport.

It mainly uses:

- TCP
- UDP

It handles segmentation, transport-level delivery, and mechanisms such as reliability and flow control depending on the protocol.

The data is divided into smaller units for transmission.

### Layer 3 – Network Layer

This layer handles IP addressing and routing.

Routers operate at this layer.

It helps packets travel from the source network to the destination network.

### Layer 2 – Data Link Layer

This layer handles communication within a local network.

It deals with frames and MAC addresses.

Switches commonly operate at this layer.

### Layer 1 – Physical Layer

This is the lowest layer.

It deals with the physical transmission of data through:

- Network cables.
- Electrical signals.
- Optical signals.
- Wireless signals.

### How Does a Request Travel?

The simplified flow is:

```text
Client / Browser
       |
       v
Layer 7 - Application
       |
       v
Layer 6 - Presentation
       |
       v
Layer 5 - Session
       |
       v
Layer 4 - Transport
       |
       v
Layer 3 - Network
       |
       v
Layer 2 - Data Link
       |
       v
Layer 1 - Physical
       |
       v
Destination Server
```

**Important:** The OSI model helps me understand where different load balancers operate.

- ALB operates at Layer 7.
- NLB operates at Layer 4.
- GWLB is associated with Layer 3 traffic and virtual network appliances.

## 3. Application Load Balancer (ALB)

Application Load Balancer works at **Layer 7 – Application Layer**.

It understands application-level traffic, especially HTTP and HTTPS requests.

This means it can inspect HTTP request information and make routing decisions based on that information.

### How Does ALB Work?

Suppose I have an e-commerce application with different services:

- Payment service
- Transaction service
- Login service

I want to route requests to different services depending on the URL path.

For example:

| Incoming Request | Destination |
|---|---|
| `amazon.com/payments` | Payment service |
| `amazon.com/transactions` | Transaction service |
| `amazon.com/login` | Login service |

I can configure an Application Load Balancer to inspect the incoming HTTP request and forward it to the appropriate target group.

### ALB Architecture

```text
                 Users
                   |
                   v
             Application ALB
                   |
          ---------------------
          |         |         |
          v         v         v
       /login   /payments  /transactions
          |         |         |
          v         v         v
       Login     Payment  Transaction
       Service   Service    Service
```

### What Can ALB Inspect?

ALB can make routing decisions using HTTP request information, including:

- Hostname.
- URL path.
- HTTP headers.
- Query strings.
- HTTP methods.
- Source IP address.

### Important Features of ALB

**1. Path-Based Routing**

Routes requests based on URL paths.

Example:

`example.com/payment`

`example.com/login`

**2. Host-Based Routing**

Routes requests based on the hostname.

Example:

- `api.example.com`
- `admin.example.com`

**3. SSL/TLS Termination**

ALB can terminate HTTPS connections at the load balancer.

This means the client establishes a secure connection with ALB, and ALB can forward traffic to backend targets using HTTP or HTTPS depending on the configuration.

**4. Advanced Routing**

ALB supports routing rules based on different HTTP request attributes.

**5. Integration with Target Groups**

ALB forwards requests to registered targets through target groups.

### When Should I Use ALB?

Use ALB when:

- Working with web applications.
- Running microservices.
- Routing traffic based on URL paths.
- Routing traffic based on hostnames.
- Using HTTP or HTTPS applications.
- Requiring advanced application-level routing.

### Example Real-World Use Case

Suppose I am developing an e-commerce website.

The website contains multiple services, such as login, payment and order management.

I can place an ALB in front of these services and configure path-based routing to forward requests to the correct target groups.

## 4. Network Load Balancer (NLB)

Network Load Balancer works at **Layer 4 – Transport Layer**.

Unlike ALB, NLB does not inspect HTTP request paths or headers to make routing decisions.

It operates using transport-level information such as:

- TCP
- UDP
- Ports
- IP addresses

### How Does NLB Work?

Suppose I am running a gaming application.

Gaming applications may require high-performance network communication and low latency.

I can place a Network Load Balancer in front of my game servers.

NLB distributes incoming connections to the registered targets.

### NLB Architecture

```text
                Users
                  |
                  v
             Network NLB
                  |
          -----------------
          |       |       |
          v       v       v
       Game     Game     Game
       Server   Server   Server
         1        2        3
```

### Important Features of NLB

**1. Layer 4 Load Balancing**

NLB operates at the transport layer and supports TCP, UDP and TLS listeners.

**2. High Performance**

NLB is designed to handle high volumes of network traffic with low latency.

**3. IP-Based Routing**

It can distribute traffic using network-level information.

**4. Static IP Addresses**

NLB supports static IP addresses for its Availability Zones, which can be useful when clients need fixed IP addresses.

**5. Source IP Preservation**

NLB can preserve the client source IP address in supported configurations.

**6. Long-Lived Connections**

NLB is useful for applications that maintain long-lived network connections.

### When Should I Use NLB?

Use NLB when:

- Working with TCP or UDP applications.
- Building gaming applications.
- Running real-time communication services.
- Working with high-performance network applications.
- Requiring static IP addresses.
- Requiring low-latency Layer 4 load balancing.

### Example Real-World Use Case

Suppose I am developing a real-time multiplayer gaming platform.

I need to distribute incoming connections across multiple game servers without inspecting HTTP paths or headers.

I can use NLB to distribute the network traffic.

## 5. Gateway Load Balancer (GWLB)

Gateway Load Balancer is different from ALB and NLB.

It is designed to deploy, scale and manage virtual network appliances.

Examples of virtual appliances include:

- Firewalls.
- Intrusion detection systems.
- Intrusion prevention systems.
- Deep packet inspection appliances.
- Security appliances.

### Why Do We Need GWLB?

Suppose an organization uses a third-party firewall application to inspect network traffic.

The organization needs to route traffic through this firewall before allowing it to reach its destination.

A Gateway Load Balancer helps distribute traffic across these virtual appliances.

### GWLB Architecture

```text
             Incoming Traffic
                    |
                    v
             Gateway Load Balancer
                    |
           ---------------------
           |         |         |
           v         v         v
        Firewall  Firewall  Firewall
        Appliance Appliance Appliance
           1         2         3
                    |
                    v
             Destination Network
```

### Important Features of GWLB

- Distributes traffic across virtual appliances.
- Helps scale security appliances.
- Supports centralized inspection architectures.
- Uses the GENEVE protocol to encapsulate traffic.
- Operates at Layer 3 for traffic distribution.
- Helps deploy third-party network security solutions.

### What Is a Virtual Appliance?

A virtual appliance is software that performs a specific network or security function.

Examples:

- Virtual firewall.
- Virtual VPN appliance.
- Network inspection appliance.

### What Is GENEVE?

GENEVE stands for Generic Network Virtualization Encapsulation.

GWLB uses GENEVE encapsulation to send traffic to registered virtual appliances for inspection and processing.

### When Should I Use GWLB?

Use GWLB when:

- Working with virtual firewalls.
- Deploying network security appliances.
- Building traffic inspection architectures.
- Scaling third-party security appliances.
- Routing traffic through centralized inspection systems.

## 6. ALB vs NLB vs GWLB

This is the most important comparison from this lesson.

| Feature | ALB | NLB | GWLB |
|---|---|---|---|
| Full Form | Application Load Balancer | Network Load Balancer | Gateway Load Balancer |
| OSI Layer | Layer 7 | Layer 4 | Layer 3 |
| Main Purpose | Application-level routing | Network-level load balancing | Virtual appliance distribution |
| Traffic | HTTP/HTTPS, gRPC | TCP, UDP, TLS | IP traffic through GENEVE encapsulation |
| Routing | Path, host, headers and other HTTP attributes | Network-level information | Traffic distribution to virtual appliances |
| Main Use Case | Web applications and microservices | Gaming and real-time network applications | Firewalls and security appliances |
| Special Capability | Advanced HTTP routing | Static IP addresses and low latency | Scaling virtual appliances |

## 7. Real-World Examples: Which Load Balancer Should I Choose?

### Scenario 1: E-commerce Application

Suppose I am developing an e-commerce application with multiple services.

I want to route:

- `/login` to the login service.
- `/payment` to the payment service.
- `/orders` to the order service.

**Best Choice: ALB**

Reason: ALB supports Layer 7 routing based on HTTP request information.

### Scenario 2: Multiplayer Gaming Application

Suppose I am developing a multiplayer gaming platform.

I need high-performance network communication and low latency.

**Best Choice: NLB**

Reason: NLB supports Layer 4 traffic distribution and is suitable for TCP and UDP applications.

### Scenario 3: Video Streaming Platform

Suppose I am building a streaming platform that requires efficient handling of network connections and high volumes of traffic.

**Possible Choice: NLB**

Reason: NLB is suitable for low-latency Layer 4 traffic and long-lived connections.

The exact architecture depends on the streaming protocol and application design.

### Scenario 4: Firewall Application

Suppose my organization uses virtual firewall appliances to inspect incoming and outgoing traffic.

**Best Choice: GWLB**

Reason: GWLB distributes traffic across virtual network appliances and helps scale security inspection.

### Scenario 5: Multiple Websites on One Application Infrastructure

Suppose I host multiple websites:

- `app.example.com`
- `admin.example.com`
- `api.example.com`

I want to route requests based on the hostname.

**Best Choice: ALB**

Reason: ALB supports host-based routing.

## 8. Important Concepts to Remember

### Layer 4 vs Layer 7

| Layer 4 | Layer 7 |
|---|---|
| Transport Layer | Application Layer |
| Works with TCP/UDP and transport-level information | Understands HTTP/HTTPS requests |
| Does not inspect URL paths or HTTP headers for routing | Can inspect URL paths and HTTP headers |
| Used by NLB | Used by ALB |

### What Is Path-Based Routing?

Path-based routing means forwarding requests to different backend services based on the URL path.

Example:

```text
example.com/login     -> Login Service
example.com/payment   -> Payment Service
example.com/orders    -> Order Service
```

### What Is Host-Based Routing?

Host-based routing means forwarding requests based on the hostname.

Example:

```text
api.example.com       -> API Service
admin.example.com     -> Admin Service
app.example.com       -> Application Service
```

### What Is SSL/TLS Termination?

SSL/TLS termination means decrypting HTTPS traffic at the load balancer.

The load balancer can then forward the request to backend servers using HTTP or HTTPS, depending on the configuration.

### What Are Sticky Sessions?

Sticky sessions help direct requests from the same client to the same target for the duration of the configured session affinity.

This can be useful when an application maintains session information on individual servers.

The lesson discusses sticky sessions in the context of NLB and long-running streaming connections. However, sticky sessions should not be confused with a guarantee that every individual network packet belonging to a connection is independently routed to the same server.

## 9. Interview Questions and Answers

### Q1. What is a load balancer?

A load balancer distributes incoming network traffic across multiple servers or targets to improve availability, scalability and performance.

### Q2. What are the three main types of AWS load balancers covered in this lesson?

- Application Load Balancer.
- Network Load Balancer.
- Gateway Load Balancer.

### Q3. What is the difference between ALB and NLB?

ALB operates at Layer 7 and supports advanced HTTP/HTTPS routing based on paths, hostnames and other request attributes.

NLB operates at Layer 4 and distributes TCP, UDP and TLS traffic using network-level information.

### Q4. Which load balancer works at Layer 7?

Application Load Balancer.

### Q5. Which load balancer works at Layer 4?

Network Load Balancer.

### Q6. Which load balancer is used for virtual firewall appliances?

Gateway Load Balancer.

### Q7. Can ALB perform path-based routing?

Yes. ALB can route requests to different target groups based on URL paths.

### Q8. What is host-based routing?

Host-based routing forwards requests to different target groups depending on the hostname.

For example, `api.example.com` can be routed to an API service and `admin.example.com` to an admin service.

### Q9. Why is NLB useful for gaming applications?

NLB supports Layer 4 traffic distribution and is designed for high-performance, low-latency network communication.

### Q10. What is the main purpose of GWLB?

GWLB helps deploy and scale virtual network appliances such as firewalls and traffic inspection systems.

### Q11. What is the OSI model?

The OSI model is a seven-layer conceptual framework that explains how data communication takes place between networked systems.

### Q12. What is the difference between TCP and UDP?

TCP provides connection-oriented, reliable data delivery. UDP is connectionless and does not provide the same built-in delivery guarantees.

### Q13. What is SSL/TLS termination?

It is the process of handling and decrypting HTTPS traffic at the load balancer before forwarding requests to backend targets.

### Q14. What is a target group?

A target group is a collection of registered targets, such as EC2 instances, IP addresses or other supported resources, to which a load balancer forwards traffic.

## 10. Quick Revision

| Concept | Remember This |
|---|---|
| Load Balancer | Distributes incoming traffic |
| Round Robin | Distributes requests in rotation |
| OSI Model | Seven networking layers |
| Layer 7 | Application Layer |
| Layer 4 | Transport Layer |
| Layer 3 | Network Layer |
| ALB | Layer 7 load balancing |
| NLB | Layer 4 load balancing |
| GWLB | Distributes traffic to virtual appliances |
| Path-Based Routing | Routes based on URL path |
| Host-Based Routing | Routes based on hostname |
| SSL/TLS Termination | Handles HTTPS decryption at the load balancer |
| GENEVE | Encapsulation protocol used by GWLB |

## 11. Final Understanding

In this lesson, I learned what a load balancer is, why applications need load balancing, and how the OSI model helps us understand different types of load balancers.

The most important thing I learned is that choosing a load balancer depends on the application requirements.

- **ALB:** When I need advanced HTTP/HTTPS routing, such as path-based and host-based routing.
- **NLB:** When I need high-performance Layer 4 traffic distribution for TCP, UDP or TLS applications.
- **GWLB:** When I need to distribute traffic across virtual security and network appliances.

**My key takeaway:** ALB is for application-level routing, NLB is for network-level traffic distribution, and GWLB is for virtual network appliances.
