تمام يا عمر، عملته لك **README جاهز بالكامل بالإنجليزي** ومناسب لاسم الريبو
**go-concurrent-chat-system**
انسخه زي ما هو في ملف README.md.

---

# 📡 go-concurrent-chat-system

A lightweight **real-time concurrent chat system** built in Go using **net/rpc**, **TCP sockets**, **goroutines**, and **channels**.
It demonstrates how to build a fully concurrent multi-user chat service with clean separation between server logic and client interaction.

🎥 **Demo Video:**
[https://drive.google.com/file/d/1dmV43Mu3-4oaVtO5awUq0irSht-2Ei_e/view?usp=sharing](https://drive.google.com/file/d/1dmV43Mu3-4oaVtO5awUq0irSht-2Ei_e/view?usp=sharing)

---

## 🚀 Features

* Automatic user registration with unique numeric ID
* Real-time message broadcasting to all connected clients
* Non-blocking message handling using goroutines
* Dedicated message channels per client
* Join/Leave notifications
* Clean TCP/RPC architecture

---

## 🧩 Project Structure

```
📦 go-concurrent-chat-system
 ├── server.go   # Chat server (RPC + TCP + concurrency)
 ├── client.go   # Client program (register, send, receive)
 └── README.md
```

---

## 🖥 How It Works

### 🔹 1. Registration

When a client connects:

* The server generates an incremental ID
* A message channel is created for the user
* Other users receive a join notification

### 🔹 2. Sending Messages

Messages are sent via RPC call:

```
ChatServer.SendMessage()
```

The server formats the message with:

* Timestamp
* User ID
* Username
* Content

Then it forwards the message to all other clients.

### 🔹 3. Receiving Messages

Each client runs a receiving goroutine:

* Listens on the user’s channel
* Prints incoming messages instantly

This creates a concurrent real-time experience.

---

## ⚙️ Running the Project

### 1️⃣ Start the Server

```bash
go run server.go
```

Expected output:

```
Real-time chat server running on port 42586...
```

### 2️⃣ Start a Client

```bash
go run client.go
```

The client will prompt:

```
Enter your name:
```

After that, the chat session begins.

---

## 🧪 Example Output

### Client 1:

```
Enter your name: Omar
Connected as User [1] (Omar)
User [2] (Mazen) joined
[15:04:22] User [2] (Mazen): Hey Omar!
```

### Client 2:

```
Enter your name: Mazen
Connected as User [2] (Mazen)
> Hey Omar!
```

---

## 🛠 Technologies Used

* Go (Golang)
* net/rpc
* TCP Socket Programming
* Goroutines
* Channels
* Mutexes for safe concurrency

---

## 📌 Future Extensions

You can expand this system with:

* Private messaging
* Chat rooms
* WebSocket-based front-end
* Persistent message storage
* Authentication system

