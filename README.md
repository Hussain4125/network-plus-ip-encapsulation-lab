# Hands-On Lab: Introduction to IP, TCP vs. UDP, and Socket Inspection

This lab demonstrates core OSI Layer 3 (IP) and Layer 4 (TCP/UDP) networking concepts based on the CompTIA Network+ (N10-009) curriculum. Using Kali Linux, `tcpdump`, `nc` (Netcat), and `ss` (Socket Statistics), we analyze live packet encapsulation, compare connectionless vs. connection-oriented protocols, and inspect socket bindings.

---

## 📌 Prerequisites
* Linux Environment (Kali Linux / Ubuntu)
* `tcpdump`, `netcat`, and `iproute2` installed

---

## 🛠️ Lab Execution & Findings

### 1. Connectionless Transport (UDP Inspection)
We monitored loopback traffic using `tcpdump` while transmitting data over UDP port `9999`.

```bash
# Terminal 1: Packet Capture
sudo tcpdump -i lo -nn -vvv 'port 9999'

# Terminal 2: Send UDP Datagram
echo "Hello UDP" | nc -u -w 1 127.0.0.1 9999
```

* **Observation:**
  * **Protocol ID:** `proto UDP (17)`
  * **Socket Pair:** `127.0.0.1.43609 > 127.0.0.1.9999`
  * **Behavior:** Connectionless delivery—the packet was transmitted immediately without session setup, acknowledgments, or flow control.

---

### 2. Connection-Oriented Transport (TCP Session Attempt)
We attempted to send data over TCP port `9999` without an active listener to observe session management.

```bash
# Terminal 2: Attempt TCP Connection
echo "Hello TCP" | nc -w 2 127.0.0.1 9999
```

* **Observation:**
  * **Protocol ID:** `proto TCP (6)`
  * **TCP Handshake Request:** Sent `Flags [S]` (SYN packet) from ephemeral port `59856` to destination port `9999`.
  * **Error Recovery/Feedback:** Received `Flags [R.]` (RST/ACK) from target, resulting in `Connection refused`. Demonstrates formal session setup and immediate status notification.

---

### 3. Socket Inspection
We configured a TCP listener and inspected active sockets using `ss`.

```bash
# Terminal 1: Start TCP Listener
nc -l -p 9999

# Terminal 2: Inspect Sockets
ss -tuln | grep 9999
```

* **Output:**
  ```text
  tcp   LISTEN 0      1            0.0.0.0:9999       0.0.0.0:*
  ```

---

## 📊 Core Concepts Summary

| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
| :--- | :--- | :--- |
| **Connection Type** | Connection-oriented | Connectionless |
| **Reliability** | Reliable (Acknowledgments & Retransmission) | Unreliable (No acknowledgments) |
| **Flow Control** | Supported | Not supported |
| **Overhead** | Higher (Session setup/teardown) | Lower (Lightweight) |
| **Protocol Number** | 6 | 17 |

---

## 🎴 Wort Samples

<img width="1319" height="570" alt="image" src="https://github.com/user-attachments/assets/b17cf0eb-3b92-49e4-92cb-a18d937427b7" />


<img width="716" height="364" alt="image" src="https://github.com/user-attachments/assets/1844a22b-bd59-4296-9904-950f027179a2" />


```bash
pkill nc
```
