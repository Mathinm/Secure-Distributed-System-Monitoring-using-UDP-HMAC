"# Secure-Distributed-System-Monitoring-using-UDP-HMAC"



\# Secure Distributed System Monitoring using UDP \& HMAC



\## 📌 Overview



This project is a \*\*real-time distributed system monitoring tool\*\* built using Python.

It monitors multiple client nodes and tracks their CPU and memory usage over a network.



The system uses:



\* \*\*UDP communication\*\* for lightweight data transfer

\* \*\*HMAC authentication\*\* for secure message validation

\* \*\*Multi-threading\*\* for handling multiple nodes concurrently



\---



\## ⚙️ Key Features



\### 📡 Real-Time Monitoring



\* Clients continuously send:



&#x20; \* CPU usage

&#x20; \* Memory usage

\* Server displays live metrics in a dashboard



\---



\### 🔐 Secure Communication (HMAC)



\* Each message is protected using \*\*HMAC-SHA256\*\*

\* Prevents:



&#x20; \* Data tampering

&#x20; \* Unauthorized access



\---



\### 🧠 Multi-Client Support



\* Supports multiple nodes sending data simultaneously

\* Each node is tracked independently



\---



\### 🚨 Smart Alert System



\* Triggers alerts when CPU exceeds threshold

\* Uses \*\*state-based alerts\*\*:



&#x20; \* Avoids repeated spam alerts

&#x20; \* Detects recovery automatically



\---



\### 📊 Performance Metrics



Server calculates:



\* Throughput (packets/sec)

\* Average latency

\* Total packets received



\---



\### ❌ Offline Node Detection



\* Detects if a node stops sending data

\* Marks node as \*\*OFFLINE\*\* after timeout



\---



\### 🖥️ Live Dashboard



\* Continuously updates:



&#x20; \* Node status

&#x20; \* Performance metrics

&#x20; \* Recent alerts



\---



\## 🧱 System Architecture



```id="arch1"

Client Nodes  --->  UDP Network  --->  Monitoring Server

&#x20;  (CPU/Mem)        (Packets)        (Dashboard + Alerts)

```



\---



\## 📂 Project Structure



```id="tree1"

.

├── client.py    # Sends system metrics securely

├── server.py    # Receives, validates, and displays data

```



\---



\## ▶️ How to Run



\### Step 1: Install Dependencies



```bash id="cmd1"

pip install psutil

```



\---



\### Step 2: Start Server



```bash id="cmd2"

python server.py

```



\---



\### Step 3: Start Clients



```bash id="cmd3"

python client.py node1

python client.py node2

```



\---



\## 🔑 How It Works



\### Client Side



\* Collects CPU \& memory using `psutil`

\* Adds timestamp

\* Generates HMAC hash

\* Sends packet via UDP



(see )



\---



\### Server Side



\* Receives packet

\* Verifies:



&#x20; \* Secret token

&#x20; \* HMAC integrity

\* Updates node status

\* Calculates latency and throughput

\* Triggers alerts if needed



(see )



\---



\## ⚙️ Configuration



You can modify:



\* `CPU\_THRESHOLD` → Alert trigger level

\* `TIMEOUT` → Offline detection time

\* `PORT` → Communication port

\* `SECRET\_TOKEN` → Basic authentication

\* `SECRET\_KEY` → HMAC key



\---



\## ⚠️ Limitations



\* Uses UDP (no guaranteed delivery)

\* No encryption (only integrity, not confidentiality)

\* No GUI (CLI dashboard only)

\* Hardcoded configuration values



\---



\## 🚀 Future Improvements



\* Add encryption (TLS / AES)

\* Build a web dashboard (Flask / React)

\* Store metrics in a database

\* Add authentication system for nodes

\* Dockerize the system



\---



\## 💡 Real-World Applications



\* Server monitoring systems

\* IoT device monitoring

\* DevOps health dashboards

\* Distributed system tracking



\---



\## 👨‍💻 Author



Developed as part of a system design project.



\---



