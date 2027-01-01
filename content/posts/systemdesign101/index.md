---
title: "System Design for not scaling anything"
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

System design comes down to trade-offs.

## Motivation

I don't know why I am writing this. Maybe I want some attention and want to look intellectual writing about engineering-heavy stuff. Also, I noticed that my blogs are mostly about sharing things I have learned. Does that mean I am interested in teaching or something? Idk, whatever.

## Back-of-the-Envelope Calculation

The name sounds odd, but it just means doing rough math to estimate what a system needs, the way you might scribble on the back of an envelope.

Remember, this is all about rough estimates and clear assumptions:
![backofenvelope](/imgs/backofenvelope.png)

### Solution

#### Queries Per Second (QPS)

- **Daily active users (DAU):** `300 million MAU * 50% = 150 million`
- **Tweets per day:** `150 million * 2 = 300 million`
- **Average QPS:** `300 million / (24 * 3600 seconds) ≈ 3,500 QPS`
- **Peak QPS:** `2 * 3,500 ≈ 7,000 QPS`

#### Storage

Assumptions per tweet:

- **Tweet ID:** `8 bytes` (64 bits)
- **Text:** `140 bytes`
- **Media (10% of tweets):** `1 MB`

Calculations:

- **Text & ID storage per day:** `300 million * (8 + 140) bytes ≈ 44.4 GB/day` (negligible compared to media)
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

Operates at the transport layer (also known as a Network Load Balancer). It routes traffic based on IP address and TCP/UDP port. It is commonly used for non-HTTP traffic, TLS passthrough, or internal network load balancing.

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

Without TLS encrypting traffic between your device and platforms like Twitter or Instagram, anyone in the middle could read it. The steps below follow the TLS 1.2 handshake shown in the diagram. (TLS 1.3 trims this down to fewer round trips and drops static RSA key exchange in favor of ephemeral ECDHE for forward secrecy.)
![tls](/imgs/tls.png)

#### 1. TCP Handshake

Before any encryption happens, the browser and server open a TCP connection with a three-way handshake:

- The browser sends `SYN`.
- The server replies with `SYN+ACK`.
- The browser sends `ACK`.

#### 2. Certificate Check

Next, the browser and server introduce themselves and verify the server's identity with asymmetric cryptography (digital signatures):

- The browser sends `ClientHello` (with supported TLS versions and cipher suites).
- The server replies with `ServerHello`, its TLS certificate (containing its public key), and `ServerHelloDone`.
- The browser checks the certificate against trusted Certificate Authorities (CAs) to confirm the server is genuine.

#### 3. Key Exchange

Asymmetric encryption is too slow for bulk data, so both sides agree on a shared symmetric session key:

- The browser generates a pre-master secret, encrypts it with the server's public key, and sends it in `ClientKeyExchange` (or exchanges ECDHE parameters).
- With RSA key exchange, only the server can decrypt that secret using its private key. Either way, both sides derive the same symmetric session key.
- The browser sends `ChangeCipherSpec` and `Finished` to switch to encrypted mode.
- The server replies with `ChangeCipherSpec` and `Finished`.

#### 4. Data Transfer

Both sides now encrypt and decrypt all HTTP traffic using that shared symmetric session key.

## Virtualization

- With bare-metal ("serverful") setups, horizontal scaling is slow because you must install dependencies and configure the OS on each machine.
- To speed this up, we package the app and its OS into a Virtual Machine (VM) and deploy it across servers.
- Virtualization is heavy because it runs a full OS inside another OS, which led to containerization.

![Virtualization](/imgs/virtualization.png)

## Containerization

- A container is like a lightweight VM: it shares the host OS kernel while keeping application dependencies isolated.
- Container orchestration manages containers across a cluster of servers.
- When you push a new feature, the orchestrator stops old containers and starts new ones gradually, which is called a **Rolling Update**.
- Kubernetes was built on lessons from Google's Borg to orchestrate containers at scale.

![container](/imgs/container.png)

## Serverless

You run code without managing servers directly (for example, AWS Lambda). AWS spins up a Lambda execution environment on demand, reuses it while it stays warm, and shuts it down after it goes idle.

### AWS Lambda

#### Pros

- Cheap: 1 million requests cost $0.20 (plus compute duration charges)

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
- In an asynchronous master-slave (primary-replica) setup, writes go only to the master and take time to propagate to replicas, which gives you eventual consistency. Reads can come from the nearest replica. If the master crashes, writes stop until failover, and a single master limits write scalability.
  ![masterslave](/imgs/masterslave.png)
  One way around these limits is peer-to-peer (P2P) state management. It offers high availability with eventual consistency. Common P2P approaches include:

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
Each node only talks to a small set of peers (its fan-out), and the update spreads from there.

## Content Delivery Network (CDN)

Sending requests from every region directly to a single load balancer creates high latency and overload. Placing a CDN in front of it solves this by caching content closer to users based on regional demand.
Anycast assigns the same IP address to multiple edge servers, routing each user to the nearest one.
![cdn](/imgs/cdn.png)

## Bloom Filters

Consider the problem of username lookup. In a huge system, querying the database for every check will overload it. So how do we solve this?

A HashMap works, but it takes too much memory (space complexity). That is where Bloom filters help.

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

Let's take an example of a video being uploaded to YouTube. When a content creator uploads a video, it moves through different states like uploaded, processed, and succeeded or failed.
![eventsourcing](/imgs/eventsourcing.png)

So we keep an event log to know how the current state happened, and we can replay it or inspect past states whenever we need to.

### Event Log (Append-Only Log)

For example:

```json
0:{event:"video upload",data:"path",timestamp}
1:{event:"processing",data:"path",timestamp}

```

#### Hydration

Using events to reconstruct the state.

#### Replay

Re-running past events for an audit trail or debugging earlier states.

## CQRS (Command Query Responsibility Segregation) Pattern

In very complex systems, the database becomes a bottleneck, so CRUD operations are split into Commands (Create, Update, Delete) and Queries (Read).

When the read and write databases are synced asynchronously, CQRS leads to eventual consistency.
![cqrs](/imgs/cqrs.png)

## Message Queues

A message queue is a buffer that sits between services and holds messages until a consumer is ready to process them.

In a synchronous architecture, the caller sends a request and waits for the entire process to complete before it can move on. That takes time and does not scale: if a task is slow (like processing a video upload or sending emails) or traffic spikes, requests pile up and block the system.
![syncarch](/imgs/syncarc.png)
With a message queue, the producer drops a job into the queue and responds right away, while consumers pull and process jobs in the background at their own pace.
![asyncarch](/imgs/asyncarc.png)

### Queue Architecture

#### Push-Based Mechanism

In a push-based mechanism, the queue sends messages directly to the consumer.
![pushmech](/imgs/pushmech.png)

#### Pull-Based Mechanism

In a pull-based mechanism, the consumer pulls messages from the queue.
![pullmech](/imgs/pullmech.png)

### Queues in Distributed Systems

Are queues always FIFO?
In a distributed system with multiple consumers, messages might finish processing out of order, so queues are not strictly FIFO.
![distqueue](/imgs/distqueue.png)

Kafka handles this with partition keys: messages sharing the same key (for example, a user ID) go to the same partition. Since one consumer per consumer group reads a given partition, those messages stay in order.

## Pub/Sub System

In a standard message queue, each message is processed by a single consumer. In a **Publish/Subscribe (Pub/Sub)** system, a publisher sends a message to a **topic** without knowing who is listening, and every **subscriber** listening to that topic receives a copy.

For example, when a user places an order, the Order Service publishes an `order_created` event. The Email Service, Inventory Service, and Analytics Service can all subscribe to that topic and react independently.
![pub/sub](/imgs/pub_sub.png)

## Fan-Out Architecture

**Fan-out** is a pattern where a single incoming event or message is duplicated and sent to multiple destinations or queues in parallel. It is commonly built on top of Pub/Sub.

A classic example is social media feeds: when someone posts a tweet, a fan-out service pushes that post to the home timelines of all their followers at once (or handles high-follower accounts separately on read).
![fanout](/imgs/fanoutarc.png)

## Rate Limiting

- Often implemented at the load balancer or API gateway (e.g., 5 req/s)

![ratelimit](/imgs/ratelimit.png)

### Algorithms

Here are the most common rate-limiting algorithms:

#### Token Bucket

There is a bucket of tokens that refills at a fixed rate up to its capacity. Each request takes a token; if the bucket is empty, the server returns HTTP 429 Too Many Requests. It's time to use our funny bucket again, ha ha.

![tokenbucket](/imgs/tokenbucket.png)

Tuning the bucket capacity and refill rate is the tricky part.

#### Leaking Bucket

Another bucket, this time with a hole in the bottom. Incoming requests fill the bucket and leak out at a steady rate to be served. If the bucket is full, extra requests get rejected with HTTP 429 Too Many Requests.

![leakybucket](/imgs/leakybucket.png)

The bucket capacity and outflow rate are the tuning factors here.

#### Fixed Window Counter

Time is divided into fixed windows, and each window allows only a fixed number of requests. Any request beyond that limit gets HTTP 429 Too Many Requests.

![fixwincou](/imgs/fixedwincou.png)

#### Sliding Window Log

Fixed windows have a flaw at the boundaries: a burst of requests right at the end of one window and the start of the next can exceed the intended limit. Sliding window log avoids this by storing the timestamp of every request.

![slidingwinlog](/imgs/slidingwinlog.png)

Maintaining that log takes a lot of memory (one timestamp per request), and expiring old timestamps from the queue takes time too.

#### Sliding Window Counter

This mixes the previous two methods. If a request arrives x% of the way into the current window, we add the current window's request count to `(100 - x)%` of the previous window's count and check if the total stays within the limit.

![slidingwincou](/imgs/slidingwincou.png)

## Real-World Case Studies

### Video Streaming (System Design)

#### Progressive Download

Traditionally, video was served via progressive download.

![progressivedown](/imgs/progressivedown.png)

Problems with this approach:

- Buffering delays before playback starts (or stalls on slow connections)
- Bandwidth waste when users stop watching before the full video finishes downloading

#### Streaming

Then came streaming, using protocols like RTMP (Real-Time Messaging Protocol) and RTSP (Real-Time Streaming Protocol).

Properties:

- Low latency
- Live streaming supported
- Efficient use of bandwidth

Problems:

- Different end devices require different video formats and codecs
- Modern 4K video chunks are huge, which strains slower connections

#### Adaptive Bitrate Streaming

Adaptive Bitrate Streaming (ABR) solves this by encoding the video into multiple resolutions and bitrates, then serving a manifest (such as MPEG-DASH) so each player can request the quality that fits its current bandwidth.

![creatoradaptive.png](/imgs/creatoradaptive.png)

![useradaptive.png](/imgs/useradaptive.png)

### Payments System (System Design)

A payment system is a complex combination of protocols, banks, wallets, and users.

Digital wallets rely on a settlement bank to communicate with the Real-Time Gross Settlement (RTGS) system, since non-bank parties cannot interact with that protocol directly (for example, eSewa settling through Nabil Bank).

![paymentssystem](/imgs/paymentssystem.png)

### Multi-Conference Video Calls (System Design)

#### When Only 2 Peers

With two peers, they can connect directly over WebRTC (UDP).

![twopeers](/imgs/twopeers.png)

#### With Multiple Peers

In a mesh P2P setup, every peer sends its stream to every other peer, which does not scale well.

![multipeers](/imgs/multipeers.png)

#### Multipoint Control Unit (MCU)

![forwardingunit](/imgs/forwardingunit.png)

Cons of an MCU:

- Consumes a lot of CPU (decoding, combining, and re-encoding every stream)
- Adds latency (lag)

#### Selective Forwarding Unit (SFU)

Each peer sends its stream to the SFU, which forwards the other peers' streams directly without re-encoding them.

![selectiveforunit](/imgs/selectiveforunit.png)
