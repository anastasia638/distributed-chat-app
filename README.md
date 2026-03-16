# Distributed Chat Application

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Sockets](https://img.shields.io/badge/Networking-Sockets-green) ![Threading](https://img.shields.io/badge/Concurrency-Threading-orange) ![Status](https://img.shields.io/badge/Status-Active-brightgreen)

> A multi-client real-time chat application using Python TCP sockets and multi-threading, demonstrating distributed systems principles such as concurrency, message broadcasting, and client/server architecture.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Author](#author)

## Overview

This project implements a distributed chat system where multiple clients connect to a central server over TCP. The server handles each client in a dedicated thread and broadcasts messages to all connected users in real time.

## Features

- **Multi-client support** — concurrent connections handled via threading
- **Real-time messaging** — instant broadcast to all connected users
- **Username registration** — clients choose a unique nickname on connect
- **Graceful disconnect** — server notifies other users when someone leaves
- **Command interface** — `/quit` to exit, `/list` to see active users

## Architecture

```
[Client 1] \
[Client 2] ----> [Central Server (TCP)] ----> Broadcasts to all clients
[Client 3] /

Server: binds to a port, accepts connections, spawns a thread per client
Client: connects, reads stdin, sends messages, displays received messages
```

## Technologies

- **Language:** Python 3.x
- **Libraries:** `socket`, `threading`, `select`
- **Protocol:** TCP/IP
- **Architecture:** Client-Server (star topology)

## Project Structure

```
distributed-chat-app/
├── server.py          # Main server: accepts connections, manages threads
├── client.py          # Client: connects to server, sends/receives messages
├── utils.py           # Shared utilities: message formatting, constants
└── README.md
```

## How to Run

```bash
git clone https://github.com/anastasia638/distributed-chat-app.git
cd distributed-chat-app

# Start the server (Terminal 1)
python3 server.py --host 0.0.0.0 --port 5050

# Connect clients (Terminal 2, 3, ...)
python3 client.py --host 127.0.0.1 --port 5050
```

## Skills Demonstrated

- **Socket Programming:** TCP server setup, accept loop, bidirectional communication
- **Concurrency:** Thread-per-client model with shared state management
- **Distributed Systems:** Broadcast messaging, fault tolerance on disconnect
- **Protocol Design:** Simple application-layer protocol over raw sockets

## Author

**Meriem Silmi** — Computer Science Student, France  
Licence 3 | Université Lyon 1
