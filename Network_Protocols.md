
### Network Commands
-Network commands are specialized text-based instructions you enter into your system’s command-line interface to diagnose, configure and troubleshoot network connections. These powerful tools give you direct access to networking functions without navigating through graphical interfaces.


## Know your IP address
-displays all ip addresses assigned to the system
-hostname -I
-![alt text](hostname.png)


## Display listening Ports and which processes owns the Ports
-ss -tuln
 -Displays all listening TCP and UDP ports without resolving
hostnames.
 -![alt text](<Screenshot From 2026-07-26 09-09-12.png>)
-sudo ss -tulpn
 -Displays all listening TCP and UDP sockets along with the process
name and PID
using each port
 -![alt text](<Screenshot From 2026-07-26 09-09-28.png>)
-Breakdown of the flags:
    -t — TCP sockets
    -u — UDP sockets
    -l — only listening sockets (not established connections)
    -p — show the process (PID/name) using the socket — requires sudo
    -n — show numeric ports instead of resolving service names (faster, avoids DNS lookups)


## Download a WebPage
-Downloads files from the internet using protocols such as HTTP, HTTPS, or
FTP.(DNS,TCP,HTTP)
-wget webpage address   (https://example.com)
-wget https://github.com/git/git/blob/master/README.md

-Internal Working:
    -DNS Lookup
    -Find Server IP
    -TCP connection
    -HTTP get request
    -receive file data
    -write to disk


## Test Rechability && Latency
-ping sends ICMP Echo Request packets to a target host and waits for Echo Reply packets. It tells you three things: is the host reachable, how long does a round trip take (latency), and is any traffic being lost (packet loss).

-ping google.com (ping continuously (Ctrl+C to stop))
    -![alt text](<Screenshot From 2026-07-26 09-11-00.png>)
    -icmp_seq — sequence number of the packet
    -ttl=116 — Time To Live remaining when the packet arrived
    -time=9.13 ms — round-trip latency for that packet.
    -0% packet loss — every packet sent got a reply
    the connection is stable.
    -rtt min/avg/max/mdev — summary statistics: minimum, average, maximum round-trip time
    -64 bytes (Size of the reply packet)


-ping -c 5 google.com  (send exactly 5 packets then stop)
-ping -i 2 google.com  (wait 2 seconds between packets)

## Show && Configure Network Interfaces
-ifconfig displays and configures the kernel's network interfaces — their IP addresses, MAC addresses, MTU, and traffic statistics (packets/bytes sent and received, errors, drops).


-ifconfig                     (show all active interfaces)
 -![alt text](<Screenshot From 2026-07-26 09-13-33.png>)

# Reading your output
-wlp4s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.5  netmask 255.255.255.0  broadcast 192.168.1.255
        ether e8:d0:fc:8c:e3:ff
-wlp4s0 — your Wi-Fi interface (predictable naming: wl = wireless, p4s0 = PCI bus location).
-inet 192.168.1.5 — your device's IPv4 address on the local network.
-ether e8:d0:fc:8c:e3:ff — the interface's MAC (hardware) address.
-RUNNING — the interface is up and has carrier (physically connected/associated).
-RX packets (Packets received)
-TX packets (Packets transmitted)
-MTU (Maximum Transmission Unit)
# Other interfaces seen in your output:

-lo — the loopback interface (127.0.0.1), used for the machine to talk to itself.
-docker0 / br-xxxxxxxx — virtual bridges created by Docker for container networking. Not your real network.
-enp3s0 — your wired Ethernet port, currently down (no inet line = not connected).



-ifconfig -a                  (show all interfaces, including down ones)
-ifconfig wlp4s0   
 -Screenshot From 2026-07-26 09-13-45.png            (show only one interface)
-sudo ifconfig wlp4s0 down     (disable an interface)
-sudo ifconfig wlp4s0 up       (enable an interface)



## Secure Remote Login
-ssh (Secure Shell) opens an encrypted connection to a remote machine, letting you get a command-line session on it, run commands remotely.

-ssh username@192.168.1.10                (connect to a remote machine)
-ssh user@host "df -h"                     (run a single remote command and exit)
-sudo systemctl status ssh     (is the SSH server running?)
 -![alt text](<Screenshot From 2026-07-26 09-15-06.png>)
-sudo systemctl enable --now ssh   (enable it)
-What happens internally?
        -DNS resolves hostname.
        -TCP connection to port 22
        -SSH key exchange
        -Authentication
        -Encrypted terminal session starts.
-sudo apt install openssh-server -y (to install ssh)

## curl(Client URL)
-It is a command-line tool used to transfer data to or from a server using protocols like:
    -HTTP
    -HTTPS
    -FTP
    -SFTP
    -SMTP
    -IMAP
    -LDAP
    -and many more

-Why use it?
    -Suppose your Express backend is running on:
    -http://localhost:3000
    -Instead of opening a browser, you can test it directly.
    -curl http://localhost:3000
-Internal working of curl
    -curl
    -DNS Lookup
    -Get Google's IP
    -TCP Connection (Port 443)
    -TLS Handshake
    -HTTPS GET Request
    -Google Server
    -HTTP Response
    -Display Response

## nslookup (Name Server Lookup)
-Its purpose is to query DNS servers and resolve domain names into IP addresses (and vice versa for reverse lookups).

-Why do we use nslookup
    -Humans remember names:
    -google.com
    -Computers communicate using IP addresses:
    -142.250.x.x
    -nslookup asks a DNS server:
    -"What IP address belongs to this domain?"
-Internal working
    -nslookup google.com
    -DNS Query
    -Configured DNS Server
    -Search DNS Records
    -Return IP Address
    -Display Result
-nslookup google.com
    -Meaning:
    -Server → DNS server that answered your query.
    -Address → The DNS server's IP address.
    -Name → Domain name you looked up.
    -Address → IP address of that domain.
![alt text](nslookup.png)