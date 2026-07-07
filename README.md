
# TCP Chat Server in C

A TCP-based chat server written in **C** using the POSIX socket API. This project is part of my systems programming learning journey and focuses on understanding how network applications communicate over TCP, how the operating system manages sockets, and how multiple clients can interact with a single server.

The project starts as a simple echo server and gradually evolves into a multi-client chat server with support for concurrent connections.

---

## Goals
This project is designed to build a practical understanding of:
* TCP/IP networking
* POSIX socket programming
* Client-server architecture
* Blocking I/O
* Multiplexed I/O using `select()`
* Concurrent server design
* Binary data transmission
* Linux system calls

---

## Planned Features
### Phase 1 — Echo Server
* [ ] Create a TCP socket
* [ ] Bind to a port
* [ ] Listen for incoming connections
* [ ] Accept client connections
* [ ] Receive messages
* [ ] Echo messages back to the client

---
### Phase 2 — Chat Server
* [ ] Support multiple clients
* [ ] Broadcast messages
* [ ] Client usernames
* [ ] Join/leave notifications
* [ ] Graceful client disconnect

---
### Phase 3 — Advanced Networking

* [ ] Non-blocking sockets
* [ ] `select()` based event loop
* [ ] Private messaging
* [ ] Message timestamps
* [ ] Logging
* [ ] Configuration file
* [ ] File transfer
* [ ] Graceful shutdown

---

## Project Structure
This is how the planning is being done right now but will update this after the finalization of the repository.
```text
tcp-chat-c/
├── include/
│   ├── server.h
│   ├── client.h
│   └── socket_utils.h
│
├── src/
│   ├── main.c
│   ├── server.c
│   ├── client.c
│   └── socket_utils.c
│
├── tests/
├── docs/
├── Makefile
├── LICENSE
└── README.md
```
---

## High-Level Architecture

## High-Level Architecture

```mermaid
flowchart TD
    C[Client]

    C -->|TCP| A[Client A]
    C -->|TCP| B[Client B]

    A --> S
    B --> S

    subgraph Server["TCP Server"]
        S["Socket Interface"]
        S1["socket()"]
        S2["bind()"]
        S3["listen()"]
        S4["accept()"]
        S5["recv() / send()"]

        S --> S1
        S1 --> S2
        S2 --> S3
        S3 --> S4
        S4 --> S5
    end
```
---
## Technologies
* C
* POSIX Sockets
* GCC
* Make
* Linux

---

## Build

Clone the repository:

```bash
git clone https://github.com/acharyabi/tcp-chat-c.git
cd tcp-chat-c
```

Compile:

```bash
make
```

---

## Run

Start the server:

```bash
./server
```

Connect using a client:

```bash
telnet localhost 8080
```

or

```bash
nc localhost 8080
```

---

## Networking Concepts Practiced
This project focuses on understanding the following concepts:

* IPv4 addressing
* TCP communication
* Ports
* Sockets
* File descriptors
* Client-server architecture
* Blocking I/O
* Multiplexed I/O
* Concurrent servers
* Network byte order
* Partial sends and receives

---

## Linux System Calls

During this project I expect to gain experience with:

* `socket()`
* `bind()`
* `listen()`
* `accept()`
* `connect()`
* `recv()`
* `send()`
* `close()`
* `select()`
* `setsockopt()`

---

## Learning Roadmap

This repository follows the progression described in **Beej's Guide to Network Programming**.
* [ ] Echo Server
* [ ] Echo Client
* [ ] Multiple Clients
* [ ] Broadcast Server
* [ ] Chat Server
* [ ] Event-driven Server (`select()`)
* [ ] Non-blocking I/O
* [ ] File Transfer

---

## Challenges

Some of the topics explored while building this project include:

* Understanding the TCP connection lifecycle
* Managing multiple clients
* Preventing blocking operations
* Handling unexpected disconnects
* Designing a scalable server loop
* Organizing networking code into reusable modules

---

## Future Improvements

Potential extensions include:

* [ ] Thread pool
* [ ] `poll()` support
* [ ] `epoll()` (Linux)
* [ ] IPv6 support
* [ ] TLS encryption
* [ ] Authentication
* [ ] Chat rooms
* [ ] Persistent message history
* [ ] Unit tests
* [ ] Docker support

---

## References

* Beej's Guide to Network Programming
* Computer Systems: A Programmer's Perspective
* Advanced Programming in the UNIX Environment
* Linux `man` pages

---

## License

This project is licensed under the MIT License.
