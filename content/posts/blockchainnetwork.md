---
title: "How does a blockchain network work?"
date: 2025-08-15
draft: false
description: "Learn how blockchain networks work, including full nodes, miners, seed servers, transaction propagation, peer-to-peer networking, and a Go implementation."
tags:
  - blockchain
  - blockchain-architecture
  - bitcoin
  - peer-to-peer-networking
  - distributed-systems
  - golang
  - cryptocurrency
  - blockchain-node
  - mining-pool
  - proof-of-work
  - tcp-networking
  - full-node
---

## Back Story

Hey, are you curious? Curious enough to question things around you, curious enough to dig deeper to their core, curious enough to learn more than others, curious enough to break things and put them back together?

My answer is: I don't know. Sometimes I am and sometimes I'm not, and this is a story from when I was. I was reading the Bitcoin whitepaper to learn how the network stays self-sustaining and reliable. I also chatted with an LLM to learn about different blockchain network architectures. This post covers one of those architectures, called a mining pool setup.

## Introduction

In the mentioned architecture, the blockchain network is divided into 4 basic parts:

- Seed Server
- Full Node
- Miners
- User and Wallet

Below is a diagram representing this setup:
![concept](/images/nodes.png)

Now let me explain each part:

- Seed Server:
  A seed server (sometimes called a DNS seed) is a special server that helps a new node find other peers when it first joins the network, keeping track of nodes that may be active.

- Full Node:
  A full node stores the entire blockchain and keeps a mempool of transactions waiting to be mined. It is the main component in peer-to-peer networking. It connects to multiple peers, shares transactions, and broadcasts blocks/hashes found by miners.

- Miners:
  A miner's task is to find a valid hash for transactions. Multiple miners compete to find the hash first, and once found, they broadcast it to a connected nearby full node.

- User and Wallet:
  The component used to initiate transactions.

## Working

Let's talk about how these components work together:

- When a user initiates a transaction (e.g., A sends 2 BTC to B), the wallet sends that transaction to a full node over HTTP/WebSocket, or TCP if the wallet is also a node.
- When the full node receives that transaction, it validates it (e.g., checking whether user A actually has that BTC), prepares the transaction, appends it to its mempool, and gossips it to all its peers. Peers can be miners or other full nodes.
- If the receiving node is a miner, it works to find a hash that meets the blockchain's difficulty target. If it is another full node, it appends the transaction to its own mempool and re-gossips it to its connected peers over TCP.
- Suppose `miner1` finds a valid hash: it immediately broadcasts that hash to its connected nearby full node, which then rebroadcasts it to other connected nodes.
- Upon receiving the hash, the full node verifies it, since it is **hard to find, easy to verify**. The full node then appends that block with the hash and rewards the miner with the fee.

## Implementation

I tried to implement this flow for every component as closely as I could. It's not anywhere close to perfection, but I tried my best. Go is used for the implementation. Every component is containerized, and every container shares the same external Docker network called `blockchain-network` so each component can communicate with the others. More technical details can be found in the repo link below.

### Seed Server

The seed server acts as the entry point for new peers. It exposes `POST /` (`NewReq`) to register a node and return an existing peer to connect to, plus a background `checker()` goroutine that pings registered nodes every 30 seconds and removes unreachable ones.

```golang
func NewReq(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")

	defer r.Body.Close()

	body, err := io.ReadAll(r.Body)
	if err != nil {
		fmt.Printf("Error reading request body: %v\n", err)
		http.Error(w, "Failed to read request body", http.StatusInternalServerError)
		return
	}

	if len(body) == 0 {
		http.Error(w, "Empty request body", http.StatusBadRequest)
		return
	}

	var newNode set.Nodes
	if err := json.Unmarshal(body, &newNode); err != nil {
		fmt.Printf("Error unmarshaling JSON: %v\n", err)
		http.Error(w, "Invalid JSON format", http.StatusBadRequest)
		return
	}

	fmt.Printf("Received registration request from node: %s %s\n", newNode.Ip, newNode.HTTP_PORT)

	mu.Lock()
	tracknodes.Add(newNode.Ip, newNode)
	mu.Unlock()

	fmt.Printf("Added node %s to tracker. Total nodes: %d\n", newNode.Ip, len(tracknodes))

	peerNode, found := getNextAvailableNode(newNode)

	response := map[string]interface{}{}

	if !found {
		response["message"] = set.Nodes{}
		response["status"] = "first_node"
		fmt.Printf("No peers available for %s - first node in network\n", newNode.Ip)
	} else {
		response["message"] = peerNode
		response["status"] = "peer_assigned"
		fmt.Printf("Assigned peer %s to new node %s\n", peerNode.Ip, newNode.Ip)
	}

	if err := json.NewEncoder(w).Encode(response); err != nil {
		fmt.Printf("Error encoding response: %v\n", err)
	}
}
func checker() {
	fmt.Println("Node checker service started")

	for {
		for len(tracknodes) == 0 {
			fmt.Println("Checker: Waiting for nodes...")
			time.Sleep(5 * time.Second)
		}

		fmt.Printf("Checker: Pinging %d nodes\n", len(tracknodes))

		// Create a slice to store nodes to remove (to avoid modifying map while iterating)
		var nodesToRemove []string

		mu.RLock()
		for ip, node := range tracknodes {
			url := ip + ":" + node.HTTP_PORT
			fmt.Println(url)
			resp, err := http.Get(url)
			if err != nil {
				fmt.Printf("Checker: Node %s is unreachable: %v\n", url, err)
				nodesToRemove = append(nodesToRemove, ip)
				continue
			}

			resp.Body.Close()

			if resp.StatusCode != http.StatusOK {
				fmt.Printf("Checker: Node %s returned status %d\n", ip, resp.StatusCode)
				nodesToRemove = append(nodesToRemove, ip)
			} else {
				fmt.Printf("Checker: Node %s is healthy\n", ip)
			}
		}
		mu.RUnlock()

		if len(nodesToRemove) > 0 {
			mu.Lock()
			for _, ip := range nodesToRemove {
				tracknodes.Remove(ip)
				fmt.Printf("Removed unhealthy node: %s\n", ip)
			}
			mu.Unlock()
		}

		time.Sleep(30 * time.Second)
	}
}
func main() {
	fmt.Println("Starting Seed Server...")

	go checker()

	// Setup routes
	http.Handle("/", CORS(NewReq))
	http.Handle("/sendonly", CORS(SendOnly))

	http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(map[string]interface{}{
			"status":     "healthy",
			"node_count": len(tracknodes),
		})
	})

	fmt.Println("Seed Server started on :8080")
	fmt.Println("Endpoints:")
	fmt.Println("  POST /        - Register new node")
	fmt.Println("  GET  /sendonly - Get random node")
	fmt.Println("  GET  /health  - Health check")

	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### TCP Framing and Message Handler

Peers communicate over TCP using a custom 8-byte big-endian header: 4 bytes for the message type and 4 bytes for the payload length. `HandleClient` reads this header, validates the payload size, and routes the message:
- `MsgTypeGossip`: unmarshals the transaction, checks `txSet` to skip duplicates, and starts mining in a new goroutine.
- `MsgTypeBroadcast`, `MsgTypeConnect`, and `MsgTypeReqTx`: handle peer announcements, mined block broadcasts, and transaction requests.

```golang
func (peers PeersMap) HandleClient(conn net.Conn) {
	defer func() {
		fmt.Printf("Miner: Connection to %s closed\n", conn.RemoteAddr())
		conn.Close()

		// Remove from peers map when connection closes
		for peerKey, peerConn := range peers {
			if peerConn != nil && peerConn.Conn == conn {
				delete(peers, peerKey)
				fmt.Printf("Miner: Removed peer %s from peers map\n", peerKey)
				break
			}
		}
	}()

	fmt.Printf("Miner: Started handling messages from %s\n", conn.RemoteAddr())

	for {
		header, err := readFull(conn, 8)
		if err != nil {
			if err == io.EOF {
				fmt.Printf("Miner: Connection to %s closed by remote\n", conn.RemoteAddr())
			} else {
				fmt.Printf("Miner: Error reading header from %s: %v\n", conn.RemoteAddr(), err)
			}
			return
		}

		messageType := binary.BigEndian.Uint32(header[0:4])
		payloadLen := int(binary.BigEndian.Uint32(header[4:8]))

		fmt.Printf("Miner: Received message type %d with payload length %d from %s\n",
			messageType, payloadLen, conn.RemoteAddr())

		if payloadLen < 0 || payloadLen > (16<<20) {
			fmt.Printf("Miner: Invalid payload length %d from %s\n", payloadLen, conn.RemoteAddr())
			return
		}

		var payload []byte
		if payloadLen > 0 {
			payload, err = readFull(conn, payloadLen)
			if err != nil {
				fmt.Printf("Miner: Error reading payload from %s: %v\n", conn.RemoteAddr(), err)
				return
			}
		}

		switch messageType {
		case MsgTypeConnect:
			peerID := string(payload)
			fmt.Printf("Miner: Connect message from peer: %s\n", peerID)

		case MsgTypeBroadcast:
			fmt.Printf("Miner: Received broadcast from %s: %s\n", conn.RemoteAddr(), string(payload))

		case MsgTypeGossip:
			var tx Transaction
			if err := json.Unmarshal(payload, &tx); err != nil {
				fmt.Printf("Miner: Error decoding gossip transaction from %s: %v\n", conn.RemoteAddr(), err)
				continue
			}

			txSetMu.Lock()
			_, seen := txSet[tx.Id]
			if !seen {
				txSet[tx.Id] = struct{}{}
			}
			txSetMu.Unlock()

			if seen {
				fmt.Printf("Miner: Transaction %s already received\n", tx.Id)
				continue
			}

			fmt.Printf("Received NEW transaction from %s: %+v\n", conn.RemoteAddr(), tx)
			rawtx := string(tx.Pre_hash + tx.From + tx.To + tx.Amount + tx.Timestamp)

			go func(tx Transaction, rawtx string) {
				hash := make(chan string)
				go Mine.Mine(rawtx, 6, hash)
				minedHash := <-hash
				fmt.Printf("Finished mining tx %s, hash: %s time %s\n", tx.Id, minedHash, time.Now())
				peers.BroadCast(minedHash, tx.Id)
			}(tx, rawtx)

		case MsgTypeReqTx:
			fmt.Printf("Miner: Received transaction request from %s: %s\n", conn.RemoteAddr(), string(payload))

		default:
			fmt.Printf("Miner: Unknown message type %d from %s\n", messageType, conn.RemoteAddr())
		}
	}
}
```

### Proof-of-Work Mining

`Mine` brute-forces a `pow` nonce by appending it to the raw transaction string and computing its SHA-256 hash (`CalculateHash`). It keeps incrementing `pow` until the hex hash starts with `difficulty` leading zeros, then sends the winning hash and nonce back through the `foundhash` channel.

```golang
func CalculateHash(rawtx string, pow int) string {
	blockData := rawtx + strconv.Itoa(pow)
	blockHash := sha256.Sum256([]byte(blockData))
	return fmt.Sprintf("%x", blockHash)
}

func Mine(rawtx string, difficulty int, foundhash chan string) {
	pow := 0
	hash := ""
	fmt.Println("Mining ....")
	for !strings.HasPrefix(hash, strings.Repeat("0", difficulty)) {
		pow++
		hash = CalculateHash(rawtx, pow)
	}
	powstr := strconv.Itoa(pow)
	foundhash <- hash + "|" + powstr
}
```

### Broadcasting the Mined Hash

Once a miner finds a valid hash, `BroadCast` packs `id + "|" + hash` behind an 8-byte `MsgTypeBroadcast` header and sends the frame to every peer in `peers`, locking each peer's mutex (`peerConn.Mu`) before writing to its TCP connection.

```golang
func (peers PeersMap) BroadCast(hash string, id string) {
	var header bytes.Buffer

	payload := id + "|" + hash
	data := []byte(payload)

	binary.Write(&header, binary.BigEndian, uint32(MsgTypeBroadcast))
	binary.Write(&header, binary.BigEndian, uint32(len(data)))

	finalMessage := append(header.Bytes(), data...)

	for peerKey, peerConn := range peers {
		peerConn.Mu.Lock()
		fmt.Printf("BroadCasting to: %s\n", peerKey)
		_, err := peerConn.Conn.Write(finalMessage)
		peerConn.Mu.Unlock()

		if err != nil {
			fmt.Printf("Error sending broadcast to %s: %v\n", peerKey, err)
			continue
		}
	}
}
```

[![Repo Link](https://img.shields.io/badge/GitHub-Minor%20Project-blue?logo=github)](https://github.com/Aashish1-1-1/minor)
