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

📥 Installation
Compile Server
g++ server.cpp -o server -pthread

Compile Client
g++ client.cpp -o client -pthread

▶️ Usage
Start the Server
./server

Start Clients
./client Lahore 5001
./client Karachi 5002
./client Islamabad 5003


Format: ./client <CampusName> <Unique_UDP_Port>

💬 Client Commands
Command	Description
CampusName:Message	Send direct TCP message
BROADCAST:Message	Send broadcast request to server
exit / quit	Close the client
📝 Example
Lahore → Karachi
Karachi:Hello from Lahore!


Karachi receives:

FROM Lahore: Hello from Lahore!

Server Broadcast
BROADCAST:Class timings updated


All clients receive via UDP:

*** UDP BROADCAST RECEIVED ***
SERVER BROADCAST: Class timings updated

📡 Technologies Used

C++ (Sockets + STL + Threads)

TCP & UDP Transport

select() I/O multiplexing

POSIX threading

Map-based client registry

📌 Purpose

Designed as an academic networking project to demonstrate:

real-time distributed communication

socket programming

message routing

broadcast mechanisms

multi-node message exchange
Registers itself with server

Sends direct messages

Receives routing messages + broadcasts simultaneously
