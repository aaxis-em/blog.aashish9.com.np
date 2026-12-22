---
title: "System Design for hacker"
showTableOfContents: true
date: 2026-11-29
draft: false
---

## Introduction

Operating software at scale brings a different set of problems than running it on a single machine. System design is never fixed; it changes based on traffic patterns and platform needs. Two main goals drive most designs:

- Scale the system as demand grows
- Keep it reliable when things fail

Take Netflix and YouTube. Both stream video, yet their traffic patterns look very different.

| Aspect       | Netflix                                                           | YouTube                                                 |
| ------------ | ----------------------------------------------------------------- | ------------------------------------------------------- |
| **Traffic**  | You can predict traffic spikes and pre-scale (deterministic)      | Hard to predict directly; estimated with ML and signals |
| **Solution** | Pre-load the CDN with the first few minutes of a movie at release | Pre-warm servers continuously                           |

System design comes down to pros, cons, and trade-offs.

## Motivation

I don't know why I am writing this. Maybe I want some attention and want to look intellectual writing about engineering-heavy stuff. Also, I noticed that my blogs are mostly about sharing things I have learned. Does that mean I am interested in teaching or something? Idk, whatever.

## Back-of-the-Envelope Calculation

The name may sound odd, but it is simply a quick method to estimate the resources a system needs. The phrase comes from doing rough math on any scrap paper handy, like the back of an envelope.

Remember, this is all about rough estimates and clear assumptions:
![backofenvelope](/imgs/backofenvelope.png)

### Solution

#### Queries Per Second (QPS)

- **Daily active users (DAU):** `300 million * 50% = 150 million`
- **Tweets per day:** `150 million * 2 = 300 million`
- **Average QPS:** `300 million / (24 * 3600 seconds) ≈ 3,500 QPS`
- **Peak QPS:** `2 * 3,500 ≈ 7,000 QPS`

#### Storage

Assumptions per tweet:

- **Tweet ID:** `64 bytes`
- **Text:** `140 bytes`
- **Media (10% of tweets):** `1 MB`

Calculations:

- **Text & ID storage per day:** `300 million * (64 + 140) bytes ≈ 61.2 GB/day` (negligible compared to media)
- **Media storage per day:** `300 million * 10% * 1 MB = 30 TB/day`
- **5-year total storage:** `30 TB * 365 * 5 ≈ 55 PB`

## Scaling

As demand grows, a system needs to keep up without breaking its latency, uptime, or budget. There are two basic ways to scale:

### Vertical Scaling

Vertical scaling (scaling up) means upgrading an existing machine with more CPU, RAM, or faster storage. You keep one server and make it stronger.

#### Cons

- Downtime when adding resources
- Hardware limits: you eventually hit the maximum capacity of a single machine, and heat dissipation limits how many transistors you can pack onto a chip

### Horizontal Scaling

Horizontal scaling (scaling out) means adding more machines to your pool and spreading the workload across them. Multiple smaller servers work together as one system.

#### Cons

- Requires a load balancer, which adds complexity

## Load Balancing

You need a load balancer when scaling horizontally. Tasks like rate limiting are often handled at the load balancer.
Common load balancing algorithms include:

- Round Robin
- Least Connections
- Weighted Round Robin

Btw, I implemented some of these algorithms a long time ago [here](https://github.com/aaxis-em/LoadBalancer), using an ESP as a load balancer.

There are two basic types of load balancers:

### L4 (Layer 4) Load Balancing

Operates at the transport layer (also known as a Network Load Balancer). It routes traffic based on IP address and TCP/UDP port. It is primarily used for non-HTTP traffic or internal network load balancing.

### L7 (Layer 7) Load Balancing

Operates at the application layer (also known as an Application Load Balancer). It routes traffic based on message content, such as HTTP headers, URLs, and cookies.

### L4 vs. L7 Trade-Offs

| Trade-off              | L4 (Layer 4)                                                        | L7 (Layer 7)                                                           |
| ---------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Performance**        | Faster with lower latency (no packet payload inspection)            | Slightly slower due to TLS termination and payload inspection          |
| **Resource Usage**     | Low CPU and memory usage                                            | Higher CPU and memory usage from parsing requests                      |
| **Complexity**         | Simple setup and minimal configuration                              | More complex configuration and rule management                         |
| **Routing Capability** | Basic routing by IP address and TCP/UDP port only                   | Smart routing by URL path, headers, cookies, and request method        |
| **Security**           | Basic packet filtering and DDoS mitigation at the network level     | Stronger app-level security (WAF, TLS termination, request inspection) |
| **Health Checks**      | Basic TCP/UDP port checks                                           | Deep application-level checks (e.g., HTTP `/health` status codes)      |
| **Scalability**        | Scales easily to very high throughput and millions of connections   | Scales well, though requires more compute as traffic grows             |
| **Flexibility**        | Low flexibility; works with any TCP/UDP protocol without knowing it | High flexibility for microservices, A/B testing, and canary deploys    |

## SSL, TLS, and HTTPS

### HTTPS

HTTPS is an extension of the HTTP protocol.
![https](/imgs/https.png)

In HTTPS, data is encrypted using TLS (Transport Layer Security).

Note: SSL is an older, obsolete predecessor to TLS, so we will skip it here.

### TLS

We use platforms like Twitter and Instagram every day. Without encryption between those servers and our devices, anyone in the middle could read the traffic. That is why the internet uses TLS.
![tls](/imgs/tls.png)

#### 1. TCP Handshake

Before any encryption happens, the browser and server open a TCP connection with a three-way handshake:

- The browser sends `SYN`.
- The server replies with `SYN+ACK`.
- The browser sends `ACK`.

#### 2. Certificate Check

Next, the browser and server introduce themselves and verify identity with asymmetric encryption:

- The browser sends `ClientHello` (with supported TLS versions and cipher suites).
- The server replies with `ServerHello`, its SSL/TLS certificate (containing its public key), and `ServerHelloDone`.
- The browser checks the certificate against trusted Certificate Authorities (CAs) to confirm the server is genuine.

#### 3. Key Exchange

Asymmetric encryption is too slow for bulk data, so both sides agree on a shared symmetric session key:

- The browser generates a pre-master secret, encrypts it with the server's public key, and sends it in `ClientKeyExchange` (or exchanges ECDHE parameters).
- Only the server can decrypt it with its private key. Both sides then derive the same symmetric session key.
- The browser sends `ChangeCipherSpec` and `Finished` to switch to encrypted mode.
- The server replies with `ChangeCipherSpec` and `Finished`.

#### 4. Data Transfer

Both sides now encrypt and decrypt all HTTP traffic using that shared symmetric session key.

## Virtualization

- With bare-metal ("serverful") setups, horizontal scaling is slow because you must install dependencies and configure the OS on each machine.
- To speed this up, we package the app and its OS into a Virtual Machine (VM) and deploy it across servers.
- Virtualization is heavy because it runs a full OS inside another OS, which led to the need for containerization.

![Virtualization](/imgs/virtualization.png)

## Containerization

- A container is like a lightweight VM: it shares the host OS kernel while keeping application dependencies isolated.
- Container orchestration manages containers across a cluster of servers.
- When you push a new feature, the orchestrator stops old containers and starts new ones gradually, which is called a **Rolling Update**.
- Kubernetes was built on lessons from Google's Borg to orchestrate containers at scale.

![container](/imgs/container.png)

## Serverless

You run code without managing servers directly (for example, AWS Lambda). A Lambda function spins up for each request and shuts down afterward.

### AWS Lambda

#### Pros

- Cheap: 1 million requests cost $0.20

#### Cons

- Cold starts
- Max execution duration of 15 minutes
- DDoS cost amplification risk
- Vendor lock-in
- Stateless by design

## Microservice Architecture

Instead of one large monolith, you split an application into small, independent services. Each service handles a single capability (like auth, billing, or notifications), owns its own data, and talks to other services over APIs or message queues. Teams can build, deploy, and scale each piece on its own.
![us](/imgs/microservice.png)

## Scaling Data Storage

- A single data storage unit (on disk or in memory) becomes a single point of failure if you do not scale it.

![datastoragescale](/imgs/datastoragescale.png)

- Once you scale a database across multiple nodes, keeping data consistent becomes a major challenge.
- You can achieve eventual consistency using a master-slave (primary-replica) setup, since writes take time to propagate. Writes go only to the master, while reads come from the nearest replica. However, if the master crashes, writes stop, and having a single write master limits write scalability.
  ![masterslave](/imgs/masterslave.png)
  To solve these limits, we use peer-to-peer (P2P) state management. It offers high availability with eventual consistency. Common P2P approaches include:

### Broadcast

A node sends every state update directly to all other nodes in the cluster. It is simple to implement, but it does not scale well because network traffic grows rapidly as you add more nodes.
![broadcast](/imgs/broadcast.png)

If both the sender and receiver fail at the same time, the message is lost.

### Eager Broadcast

When a node receives a new update, it immediately forwards that update to its connected peers without waiting. This spreads updates quickly, though it can create duplicate messages in mesh topologies.
![eagerbroadcast](/imgs/eagerbroadcast.png)

### Gossip Protocol

Each node periodically picks a few random peers and exchanges its latest state updates with them, much like spreading rumors. Within a few rounds, the update reaches every node in the cluster. It scales well to large clusters and handles node failures gracefully, at the cost of eventual (not instant) consistency.
![gossip](/imgs/gossip.png)
Each node sends data only to a small set of peers (fan-out), and eventually it propagates to all nodes.

## Content Delivery Network (CDN)

Sending all requests from different regions directly to a single load balancer creates high latency and overload, so we place a CDN in front of the load balancer.
Anycast assigns the same IP address to multiple edge servers, routing each user to the nearest one.
![cdn](/imgs/cdn.png)

CDNs solve this by caching content closer to users based on regional request patterns.

## Bloom Filters

Consider the problem of username lookup. In a huge system, querying the database for every check will overload it. So how do we solve this?

A simple approach is a HashMap, but it uses too much memory (space complexity). Bloom filters come to the rescue.

A Bloom filter can have **false positives**, but **never false negatives**:

- If the Bloom filter says **"not present"**, the username is **available for sure**.
- If the Bloom filter says **"present"**, the username **may be taken** (check the database to confirm).

### How Do Bloom Filters Work?

A Bloom filter has two main components:

1. **Hash Functions**

   Suppose a user takes the username `@aaxis-em`. We pass it through hash functions, which output numbers (indices).
   ![hashfuncbloom](/imgs/hashfuncbloom.png)

2. **Bit Array (Buckets)**

   We take those indices and set the matching positions in a bit array (of size 10 here) to `1`.
   ![bucketbloom](/imgs/bucketbloom.png)
   When a new user tries to claim `@aaxis-em`, we pass it through the same hash functions and check those positions. Because all of them are `1`, the filter reports that `@aaxis-em` may already be taken. On the other hand, if the hash indices point to even a single `0` in the bit array, that username has never been stored, so it is available for sure.

Here is how much memory a Bloom filter needs at a 1% false-positive rate:

| Expected users | False-positive rate | Required bits | Memory |
| -------------: | ------------------: | ------------: | -----: |
|      1 million |                  1% |   9.6 million | 1.2 MB |
|     10 million |                  1% |    96 million |  12 MB |
|    100 million |                  1% |   960 million | 120 MB |
|      1 billion |                  1% |   9.6 billion | 1.2 GB |

## Event Sourcing

Tracking the current state directly in a database gets messy as systems grow, which is where event sourcing comes in.

Let's take an example of video being uploaded on youtube. When a content createor uploads a video it has different states like : uploaded,processed and successed or failed.
![eventsourcing](/imgs/eventsourcing.png)

So we keep a event log to know how a current state happened and may be replay or time travel according to need.

### Event Log (Append-Only Log)

Eg.

```json
0:{event:"video upload",data:"path",timestamp}
1:{event:"processing",data:"path",timestamp}

```

#### Hydration

Using events to reconstruct the state.

#### Replay

Audit trail and time machine

## CQRS (Command Query Responsibility Segregation) Pattern

In really really complex system database becomes bottleneck so CRUD operation is simply organized to Command (Create,Update,Delete) and Query(Read)

CQRS pattern typically results in eventual consistency.
![cqrs](/imgs/cqrs.png)

## Message Queues

A message queue is a buffer that sits between services and holds messages until a consumer is ready to process them.

In a synchronous architecture, the caller sends a request and waits for the entire process to complete before it can move on. That takes time and does not scale: if a task is slow (like processing a video upload or sending emails) or traffic spikes, requests pile up and block the system.
![syncarch](/imgs/syncarc.png)
With a message queue, the producer drops a job into the queue and responds right away, while consumers pull and process jobs in the background at their own pace.
![asyncarch](/imgs/asyncarc.png)

### Queue Architecture

#### Push Based Mechanism

In push based mechanism queue send message to consumer function.
![pushmech](/imgs/pushmech.png)

#### Pull Based Mechanism

In pull based mechanism consumer pulls the message from queue.
![pullmech](/imgs/pullmech.png)

### Queues in Distributed Systems

Is Queue FIFO?
In distributed system due to multiple consumer message may not get processed sequentially so not always FIFO
![distqueue](/imgs/distqueue.png)

To solve this kafka comes to rescue.

How??
Partitision Key ----> Single user message goes to single consumer function.

## Pub/Sub System

In a standard message queue, each message is processed by a single consumer. In a **Publish/Subscribe (Pub/Sub)** system, a publisher sends a message to a **topic** without knowing who is listening, and every **subscriber** listening to that topic receives a copy.

For example, when a user places an order, the Order Service publishes an `order_created` event. The Email Service, Inventory Service, and Analytics Service can all subscribe to that topic and react independently.

## Fan-Out Architecture

**Fan-out** is a pattern where a single incoming event or message is duplicated and sent to multiple destinations or queues in parallel. It is commonly built on top of Pub/Sub.

A classic example is social media feeds: when someone posts a tweet, a fan-out service pushes that post to the home timelines of all their followers at once (or handles high-follower accounts separately on read).

## Rate Limiting

- Implemented in the load balancer (e.g., 5 req/s)

### Algorithms

#### Token Bucket

#### Leaking Bucket

#### Fixed Window Counter

#### Sliding Window Log

#### Sliding Window Counter

## Real-World Case Studies

### Video Streaming (System Design)

### Payments System (System Design)

### Multi-Conference Video Calls (System Design)

```

```
