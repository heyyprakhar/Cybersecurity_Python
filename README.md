# PyNetcat - Local TCP Communication Lab

A Python-based, Netcat-inspired project that demonstrates TCP socket communication between a local server and client using Python's `socket` module.

## Overview

This project demonstrates how a client connects to a server running on the same host. The server sends commands to the client, and the client executes them and returns the command output.

## Project Structure

```text
.
├── server.py
├── client.py
└── README.md
```

## How It Works

1. The server creates a TCP socket and listens on `127.0.0.1:8888`.
2. The client initiates a TCP connection to the server.
3. The server sends a command to the client.
4. The client receives and executes the command.
5. The client sends the command output back to the server.
6. The server receives and displays the output.
7. The communication terminates when `exit` is received.

## Technologies Used

- Python 3
- Socket Programming
- TCP/IP
- Subprocess Module

## Learning Objectives

- Understanding TCP client-server communication.
- Learning socket creation and connection handling.
- Understanding `send()` and `recv()`.
- Learning basic command execution using Python subprocesses.

## Security Notice

This project is intended for educational purposes and local testing only. The client executes commands received from the server, which introduces significant security risks. Do not expose this implementation to untrusted networks or use it on systems without explicit authorization.

## Note

Both the server and client run on the same host using the loopback address (`127.0.0.1`). The client connection loop should include a `break` after a successful `connect()` call to prevent repeated connection attempts.
