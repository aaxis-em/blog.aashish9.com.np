---
title: "System Design 101"
showTableOfContents: true
date: 2026-11-29
draft: false
---

## Introduction

This post covers common challenges when running software at scale and ways to solve them. System design is not hardcoded or fixed. It evolves over time and differs across platforms depending on their traffic patterns. The main objectives of system design are:

- To scale the system
- To make it robust

We can explain this with a simple example: Netflix and YouTube. Both are video streaming platforms, but their traffic patterns are different.

| Aspect       | Netflix                                                           | YouTube                                                 |
| ------------ | ----------------------------------------------------------------- | ------------------------------------------------------- |
| **Traffic**  | You can predict traffic spikes and pre-scale (deterministic)      | Hard to predict directly; estimated with ML and signals |
| **Solution** | Pre-load the CDN with the first few minutes of a movie at release | Pre-warm servers continuously                           |

System design is all about pros, cons, and trade-offs.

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

Scaling means letting a system handle more demand while keeping performance, reliability, and cost acceptable. The two basic types of scaling are:

### Vertical Scaling

Vertical scaling (scaling up) means adding more resources, such as CPU, RAM, or faster storage, to an existing machine. You keep the same single server and make it more powerful.

#### Cons

- Downtime when adding resources
- Hardware limits: you eventually hit the maximum capacity of a single machine, and physical limits like heat dissipation stop you from packing more transistors indefinitely

### Horizontal Scaling

Horizontal scaling (scaling out) means adding more machines to your pool of resources and distributing the workload across them. Instead of relying on one large server, multiple smaller servers work together as a single system.

#### Cons

- Requires a load balancer, which adds a layer of complexity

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

| Trade-off              | L4 (Layer 4)                                                          | L7 (Layer 7)                                                           |
| ---------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Performance**        | Faster with lower latency (no packet payload inspection)              | Slightly slower due to TLS termination and payload inspection          |
| **Resource Usage**     | Low CPU and memory usage                                              | Higher CPU and memory usage from parsing requests                      |
| **Complexity**         | Simple setup and minimal configuration                                | More complex configuration and rule management                         |
| **Routing Capability** | Basic routing by IP address and TCP/UDP port only                     | Smart routing by URL path, headers, cookies, and request method        |
| **Security**           | Basic packet filtering and DDoS mitigation at the network level       | Stronger app-level security (WAF, TLS termination, request inspection) |
| **Health Checks**      | Basic TCP/UDP port checks                                             | Deep application-level checks (e.g., HTTP `/health` status codes)      |
| **Scalability**        | Scales easily to very high throughput and millions of connections     | Scales well, though requires more compute as traffic grows             |
| **Flexibility**        | Low flexibility; works with any TCP/UDP protocol without knowing it   | High flexibility for microservices, A/B testing, and canary deploys    |

## SSL, TLS, and HTTPS

## Virtualization

## Containerization

## Serverless

## Microservice Architecture

## Scaling Data Storage

### Broadcast

### Eager Broadcast

### Gossip Protocol

## Content Delivery Network (CDN)

## Caching

## Bloom Filters

## Event Sourcing

### Event Log (Append-Only Log)

## CQRS (Command Query Responsibility Segregation) Pattern

## Message Queues

### Sync / Async Queues

### Queue Architecture

### Queues in Distributed Systems

## Pub/Sub System

## Fan-Out Architecture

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
