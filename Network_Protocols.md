## 🌐 Network Commands

Network commands are specialized text-based instructions entered into the command-line interface to diagnose, configure, and troubleshoot network connections. These powerful tools provide direct access to networking functions without navigating graphical interfaces.

---

## Know Your IP Address

Displays all IP addresses assigned to the system.

### Command

```bash
hostname -I
```

### Screenshot

![Hostname Output](hostname.png)

---

## Display Listening Ports and Their Processes

### Show All Listening TCP & UDP Ports

```bash
ss -tuln
```

Displays all listening TCP and UDP ports without resolving hostnames.

![Listening Ports](Screenshot%20From%202026-07-26%2009-09-12.png)

### Show Listening Ports with Process Name & PID

```bash
sudo ss -tulpn
```

Displays all listening TCP and UDP sockets along with the process name and PID using each port.

![Listening Ports with Process](Screenshot%20From%202026-07-26%2009-09-28.png)

### Flag Breakdown

| Flag | Description |
|------|-------------|
| `-t` | Show TCP sockets |
| `-u` | Show UDP sockets |
| `-l` | Show only listening sockets |
| `-p` | Display process name and PID (requires `sudo`) |
| `-n` | Show numeric ports instead of resolving service names |

---

## Download a Web Page

`wget` downloads files from the Internet using protocols such as HTTP, HTTPS, or FTP.

### Syntax

```bash
wget <webpage-url>
```

### Example

```bash
wget https://github.com/git/git/blob/master/README.md
```

### Internal Working

1. DNS Lookup
2. Find Server IP
3. Establish TCP Connection
4. Send HTTP GET Request
5. Receive File Data
6. Write Data to Disk

---

## Test Reachability & Latency

`ping` sends ICMP Echo Request packets to a target host and waits for Echo Reply packets.

It tells you:

- Whether the host is reachable.
- Round-trip latency.
- Packet loss.

### Ping Continuously

```bash
ping google.com
```

Stop with **Ctrl + C**.

![Ping Output](Screenshot%20From%202026-07-26%2009-11-00.png)

### Understanding the Output

| Field | Meaning |
|------|---------|
| `icmp_seq` | Sequence number of the packet |
| `ttl=116` | Time To Live remaining when the packet arrived |
| `time=9.13 ms` | Round-trip latency |
| `0% packet loss` | Every packet received a reply |
| `rtt min/avg/max/mdev` | Minimum, average, maximum, and deviation of round-trip time |
| `64 bytes` | Size of the reply packet |

### Send Only 5 Packets

```bash
ping -c 5 google.com
```

### Wait 2 Seconds Between Packets

```bash
ping -i 2 google.com
```

---

## Show & Configure Network Interfaces

`ifconfig` displays and configures network interfaces, including IP addresses, MAC addresses, MTU, and network statistics.

### Show Active Interfaces

```bash
ifconfig
```

![Ifconfig Output](Screenshot%20From%202026-07-26%2009-13-33.png)

### Reading the Output

```text
wlp4s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST> mtu 1500
inet 192.168.1.5 netmask 255.255.255.0 broadcast 192.168.1.255
ether e8:d0:fc:8c:e3:ff
```

| Field | Meaning |
|------|---------|
| `wlp4s0` | Wi-Fi interface |
| `inet` | IPv4 address |
| `ether` | MAC address |
| `RUNNING` | Interface is connected |
| `RX packets` | Packets received |
| `TX packets` | Packets transmitted |
| `MTU` | Maximum Transmission Unit |

### Other Interfaces

- **lo** — Loopback interface (`127.0.0.1`)
- **docker0 / br-xxxxxx** — Docker virtual bridge
- **enp3s0** — Wired Ethernet interface

### Show All Interfaces

```bash
ifconfig -a
```

### Show a Specific Interface

```bash
ifconfig wlp4s0
```

![Specific Interface](Screenshot%20From%202026-07-26%2009-13-45.png)

### Disable an Interface

```bash
sudo ifconfig wlp4s0 down
```

### Enable an Interface

```bash
sudo ifconfig wlp4s0 up
```

---

## Secure Remote Login (SSH)

`ssh` (Secure Shell) creates an encrypted connection to a remote machine, allowing you to execute commands or access a terminal remotely.

### Connect to a Remote Machine

```bash
ssh username@192.168.1.10
```

### Run a Single Remote Command

```bash
ssh user@host "df -h"
```

### Check SSH Server Status

```bash
sudo systemctl status ssh
```

![SSH Status](Screenshot%20From%202026-07-26%2009-15-06.png)

### Enable SSH Server

```bash
sudo systemctl enable --now ssh
```

### Install SSH Server

```bash
sudo apt install openssh-server -y
```

### What Happens Internally?

1. DNS resolves the hostname.
2. TCP connection is established on port **22**.
3. SSH key exchange occurs.
4. User authentication.
5. Encrypted terminal session begins.

---

## curl (Client URL)

`curl` is a command-line tool used to transfer data to or from a server using many protocols, including:

- HTTP
- HTTPS
- FTP
- SFTP
- SMTP
- IMAP
- LDAP
- And many more

### Why Use curl?

Suppose your Express backend is running at:

```text
http://localhost:3000
```

Instead of opening a browser, you can test it directly.

```bash
curl http://localhost:3000
```

### Internal Working

1. DNS Lookup
2. Get Server IP Address
3. Establish TCP Connection
4. Perform TLS Handshake (HTTPS)
5. Send HTTP GET Request
6. Receive HTTP Response
7. Display Response

---

## nslookup (Name Server Lookup)

`nslookup` queries DNS servers and resolves domain names into IP addresses (and vice versa).

### Why Use nslookup?

Humans remember domain names such as:

```text
google.com
```

Computers communicate using IP addresses such as:

```text
142.250.x.x
```

`nslookup` asks a DNS server:

> "What IP address belongs to this domain?"

### Internal Working

1. Send DNS Query
2. Contact Configured DNS Server
3. Search DNS Records
4. Return IP Address
5. Display the Result

### Example

```bash
nslookup google.com
```

### Output Meaning

| Field | Meaning |
|------|---------|
| `Server` | DNS server that answered the query |
| `Address` | IP address of the DNS server |
| `Name` | Domain name searched |
| `Address` | IP address of the domain |

![nslookup Output](nslookup.png)