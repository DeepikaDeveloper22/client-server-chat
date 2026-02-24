# Client–Server Chat Application (Java, TCP/IP)

A console-based multi-client chat application built in Java using TCP/IP sockets.  
This project demonstrates client–server architecture, socket programming, and multithreaded server design.

## Features
- TCP socket-based communication  
- Multithreaded server handling multiple clients  
- Real-time message broadcasting  
- Console-based clients  

## Architecture
- The server listens on a TCP port (12345) and accepts client connections  
- Each client connection is handled in a separate thread  
- Messages sent by one client are broadcast to all connected clients  

## How to Run (Local Demo)

**Prerequisites:** Java JDK 11+ installed

### 1. Start the Server
javac ChatServer.java  
java ChatServer  

Expected output:  
Chat Server started on port 12345

### 2. Start Clients (in separate terminals)
javac ChatClient.java  
java ChatClient  

Expected output:  
Connected to chat server

### 3. Test the Chat
Type a message in one client terminal and observe it appear in the other client terminal in real time.

## Technologies
- Java  
- TCP/IP sockets  
- Multithreading  

## Testing
Tested locally by running one server and multiple clients on the same machine and verifying real-time message exchange.
