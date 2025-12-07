# NU-Information-Exchange-System
A C++ TCP + UDP based multi-campus communication system (NU-Information Exchange System). Includes server-side message routing, UDP broadcasting, per-client UDP registration, and multi-threaded client handlers.

NU-Information Exchange System (C++ TCP + UDP Messaging)

The NU-Information Exchange System is a lightweight distributed communication platform built using C++, enabling multiple campuses to communicate through a central server.
It demonstrates core networking concepts including TCP routing, UDP broadcasting, client registration, I/O multiplexing, and multi-threaded message handling.

🚀 Features

Campus-to-Campus Messaging (TCP)

Real-Time Broadcasts (UDP)

Unique UDP Port Per Client

Dynamic Campus Registration

Multi-threaded Server + Client

TCP + UDP Multiplexing via select()

Simple Command-based Terminal Messaging

🏗 System Architecture
(Client A) ---> TCP ---> (Server) ---> TCP ---> (Client B)
(Server) ---> UDP BROADCAST ---> All Clients

Server Responsibilities

Accepts new clients

Registers <CampusName>:<UDP_Port>

Routes messages between campuses

Sends UDP broadcasts to all active clients

Client Responsibilities

Opens TCP + UDP sockets

Registers itself with server

Sends direct messages

Receives routing messages + broadcasts simultaneously
