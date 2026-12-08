# 🦈 Wireshark Filter Commands – Complete Reference & Cheat Sheet

Wireshark filters are used to isolate specific network packets from captured traffic. Instead of manually analyzing thousands of packets, filters allow you to capture or display only the exact traffic required for troubleshooting, network engineering, or security investigations.

---
![](images/1.png)
## 1. Capture Filters vs. Display Filters

Wireshark utilizes two distinct filtering engines depending on whether you are filtering traffic **before** or **after** it is recorded.

| Feature | Capture Filter | Display Filter |
| :--- | :--- | :--- |
| **When Applied** | Before starting packet capture | After packets are already captured |
| **Function** | Determines what traffic Wireshark records to disk | Determines what traffic Wireshark shows on screen |
| **Syntax** | BPF (Berkeley Packet Filter) syntax | Wireshark proprietary filter syntax |
| **Data Recovery** | **Cannot** recover packets excluded during capture | **Can** show/hide packets non-destructively |
| **Performance** | Saves disk space and CPU during heavy traffic | Uses more RAM/CPU if capture file is huge |
| **Example** | `port 80` or `host 192.168.1.100` | `tcp.port == 80` or `ip.addr == 192.168.1.100` |

---

## 2. Capture Filters (BPF Syntax)

Capture filters are entered in the **Capture Options** bar before starting a live capture. They rely on Berkeley Packet Filter (BPF) syntax.

### 2.1 Filtering by IP Address & Host
* **Traffic to or from a specific IP:**
  ```text
  host 172.18.5.4
  ```
* **Traffic originating from a specific IP (Source):**
  ```text
  src host 172.18.5.4
  ```
* **Traffic destined for a specific IP (Destination):**
  ```text
  dst host 172.18.5.4
  ```
* **Exclude a specific host:**
  ```text
  not host 192.168.1.50
  ```

### 2.2 Filtering by Network Range (CIDR & Subnet)
* **Traffic to or from an entire subnet (CIDR):**
  ```text
  net 192.168.0.0/24
  ```
* **Traffic originating from a specific network:**
  ```text
  src net 192.168.0.0/24
  ```
* **Traffic destined for a specific network:**
  ```text
  dst net 192.168.0.0/24
  ```
* **Alternative subnet mask syntax:**
  ```text
  net 192.168.0.0 mask 255.255.255.0
  ```

### 2.3 Filtering by Port & Port Ranges
* **Capture DNS traffic (Port 53):**
  ```text
  port 53
  ```
* **Capture HTTP (80), HTTPS (443), or SSH (22):**
  ```text
  port 80
  port 443
  port 22
  ```
* **Capture multiple specific ports:**
  ```text
  port 80 or port 443 or port 8080
  ```
* **Capture only source or destination ports:**
  ```text
  src port 443
  dst port 53
  ```
* **Capture TCP traffic within a port range:**
  ```text
  tcp portrange 1501-1549
  ```
* **Capture UDP traffic within a port range:**
  ```text
  udp portrange 10000-20000
  ```
* **Exclude specific web/mail ports for a host:**
  ```text
  host www.example.com and not (port 80 or port 25)
  ```

### 2.4 Filtering by Protocol
* **IPv4 or IPv6 only:**
  ```text
  ip
  ip6
  ```
* **Transport layer protocols (TCP / UDP / ICMP):**
  ```text
  tcp
  udp
  icmp
  ```
* **ARP traffic only:**
  ```text
  arp
  ```
* **Exclude ARP and DNS noise:**
  ```text
  not arp and port not 53
  ```

### 2.5 Layer 2 / Ethernet & VLAN Filtering
* **Capture specific MAC address:**
  ```text
  ether host 00:11:22:33:44:55
  ```
* **Capture only EAPOL (WPA/WPA2 Enterprise Authentication) traffic:**
  ```text
  ether proto 0x888e
  ```
* **Exclude LLDP multicast traffic:**
  ```text
  not ether dst 01:80:c2:00:00:0e
  ```
* **Capture only Unicast traffic (exclude Broadcast & Multicast):**
  ```text
  not broadcast and not multicast
  ```
* **Capture VLAN-tagged traffic (802.1Q):**
  ```text
  vlan
  vlan 100
  ```

---

## 3. Display Filters (Wireshark Syntax)

Display filters are typed into the **Display Filter Bar** at the top of Wireshark after traffic is captured.

### 3.1 IP Address & Subnet Filtering
* **Traffic to or from a specific IP:**
  ```wireshark
  ip.addr == 192.168.1.100
  ```
* **Traffic from a specific source IP:**
  ```wireshark
  ip.src == 192.168.1.100
  ```
* **Traffic going to a specific destination IP:**
  ```wireshark
  ip.dst == 10.0.0.5
  ```
* **Communication strictly between two specific IPs:**
  ```wireshark
  ip.addr == 192.168.1.100 && ip.addr == 10.0.0.5
  ```
* **Exclude traffic involving a specific IP:**
  ```wireshark
  !(ip.addr == 192.168.1.100)
  ```
* **Filter by IPv4 Subnet (CIDR):**
  ```wireshark
  ip.addr == 192.168.1.0/24
  ```
* **Filter by IPv6 Address:**
  ```wireshark
  ipv6.addr == 2001:db8::1
  ```
* **Filter by Time-to-Live (TTL) (Useful for OS fingerprinting or routing loops):**
  ```wireshark
  ip.ttl < 64
  ip.ttl == 128
  ```

### 3.2 Protocol & Port Filtering
* **Common Protocols:**
  ```wireshark
  http
  dns
  tcp
  udp
  icmp
  arp
  tls
  dhcp
  ssh
  ftp
  smtp
  ```
* **Exclude common background noise (ARP, DNS, SSDP, mDNS):**
  ```wireshark
  !(arp || dns || ssdp || mdns)
  ```
* **TCP / UDP Ports:**
  ```wireshark
  tcp.port == 443
  tcp.dstport == 80
  tcp.srcport == 8080
  udp.port == 53
  ```
* **Filter multiple ports using the `in` operator:**
  ```wireshark
  tcp.port in {80 443 8080 8443}
  ```
* **HTTP running on non-standard ports:**
  ```wireshark
  http && tcp.port != 80 && tcp.port != 443
  ```

---

## 4. TCP Flags, Connection & Performance Analysis

### 4.1 TCP Flags
* **TCP SYN packets (Connection initiation):**
  ```wireshark
  tcp.flags.syn == 1
  ```
* **SYN packets without ACK (Initial connection request / Port scan indicator):**
  ```wireshark
  tcp.flags.syn == 1 && tcp.flags.ack == 0
  ```
* **SYN-ACK packets (Server accepting connection):**
  ```wireshark
  tcp.flags.syn == 1 && tcp.flags.ack == 1
  ```
* **TCP ACK packets:**
  ```wireshark
  tcp.flags.ack == 1
  ```
* **TCP RST packets (Abrupt connection reset/rejection):**
  ```wireshark
  tcp.flags.reset == 1
  ```
* **TCP FIN packets (Graceful connection termination):**
  ```wireshark
  tcp.flags.fin == 1
  ```
* **TCP PSH packets (Push buffered data immediately to application):**
  ```wireshark
  tcp.flags.push == 1
  ```
* **Xmas Scan detection (FIN, PSH, and URG flags all set):**
  ```wireshark
  tcp.flags.fin == 1 && tcp.flags.push == 1 && tcp.flags.urg == 1
  ```
* **NULL Scan detection (No flags set at all):**
  ```wireshark
  tcp.flags == 0x000
  ```

### 4.2 TCP Performance & Troubleshooting
* **TCP Retransmissions (Packet loss or congestion):**
  ```wireshark
  tcp.analysis.retransmission
  ```
* **Fast Retransmissions:**
  ```wireshark
  tcp.analysis.fast_retransmission
  ```
* **Duplicate ACKs (Indicates missed packets):**
  ```wireshark
  tcp.analysis.duplicate_ack
  ```
* **TCP Zero Window (Receiver buffer is full; cannot accept more data):**
  ```wireshark
  tcp.window_size == 0
  ```
* **Zero Window excluding RST packets:**
  ```wireshark
  tcp.window_size == 0 && tcp.flags.reset != 1
  ```
* **Out-of-Order TCP segments:**
  ```wireshark
  tcp.analysis.out_of_order
  ```
* **All TCP Analysis anomalies (Errors/Warnings):**
  ```wireshark
  tcp.analysis.flags
  ```
* **High round-trip time (Slow network response > 200ms):**
  ```wireshark
  tcp.analysis.ack_rtt > 0.2
  ```

---

## 5. Application Layer Protocol Analysis

### 5.1 HTTP Traffic Analysis
* **All HTTP requests or responses:**
  ```wireshark
  http.request
  http.response
  ```
* **Filter by HTTP Method:**
  ```wireshark
  http.request.method == "GET"
  http.request.method == "POST"
  http.request.method == "PUT"
  http.request.method == "DELETE"
  ```
* **Filter by HTTP Response Status Code:**
  ```wireshark
  http.response.code == 200
  http.response.code == 404
  http.response.code >= 400
  ```
* **Search HTTP URI / URL:**
  ```wireshark
  http.request.uri contains "login"
  http.request.full_uri contains "admin"
  ```
* **Filter by HTTP Host header (Website domain):**
  ```wireshark
  http.host contains "example.com"
  ```
* **Inspect User-Agent strings (Detect scripts/bots like curl, python, wget):**
  ```wireshark
  http.user_agent contains "curl"
  http.user_agent contains "python"
  http.user_agent contains "Wget"
  ```
* **Find HTTP packets with Cookies or Authorization headers:**
  ```wireshark
  http.cookie
  http.authorization
  ```

### 5.2 DNS Traffic Analysis
* **All DNS queries (Requests):**
  ```wireshark
  dns.flags.response == 0
  ```
* **All DNS responses:**
  ```wireshark
  dns.flags.response == 1
  ```
* **Filter DNS queries for a specific domain:**
  ```wireshark
  dns.qry.name == "example.com"
  dns.qry.name contains "malicious"
  ```
* **Filter by DNS Record Type:**
  ```wireshark
  dns.qry.type == 1     # A Record (IPv4)
  dns.qry.type == 28    # AAAA Record (IPv6)
  dns.qry.type == 15    # MX Record (Mail)
  dns.qry.type == 16    # TXT Record (Often abused for DNS tunneling/C2)
  ```
* **Find failed DNS lookups (NXDOMAIN, SERVFAIL, etc.):**
  ```wireshark
  dns.flags.rcode != 0
  dns.flags.rcode == 3  # NXDOMAIN (Domain does not exist - DGA indicator)
  ```
* **Detect unusually long DNS queries (Potential DNS Tunneling / Exfiltration):**
  ```wireshark
  dns && frame.len > 150
  ```

### 5.3 TLS / HTTPS Traffic Analysis
* **TLS Client Hello (Initial handshake from client):**
  ```wireshark
  tls.handshake.type == 1
  ```
* **TLS Server Hello (Server response in handshake):**
  ```wireshark
  tls.handshake.type == 2
  ```
* **Filter by Server Name Indication (SNI - Reveals domain name in HTTPS):**
  ```wireshark
  tls.handshake.extensions_server_name contains "github.com"
  ```
* **Filter by TLS Version:**
  ```wireshark
  tls.record.version == 0x0301   # TLS 1.0 (Deprecated/Insecure)
  tls.record.version == 0x0303   # TLS 1.2
  tls.handshake.extensions.supported_version == 0x0304 # TLS 1.3
  ```
* **TLS Alert messages (Handshake failures / Certificate errors):**
  ```wireshark
  tls.alert_message
  ```

### 5.4 DHCP, ARP, ICMP & FTP/SMTP
* **DHCP Traffic (IP assignment / Rogue DHCP detection):**
  ```wireshark
  dhcp
  dhcp.option.dhcp == 1  # DHCP Discover
  dhcp.option.dhcp == 2  # DHCP Offer
  ```
* **ARP Spoofing / Gratuitous ARP detection:**
  ```wireshark
  arp.duplicate-address-detected
  arp.isgratuitous == 1
  ```
* **ICMP Ping Requests & Replies:**
  ```wireshark
  icmp.type == 8   # Echo (Ping) Request
  icmp.type == 0   # Echo (Ping) Reply
  icmp.type == 3   # Destination Unreachable
  ```
* **Cleartext Credentials in FTP / Telnet / SMTP:**
  ```wireshark
  ftp.request.command == "USER" || ftp.request.command == "PASS"
  smtp.req.command == "AUTH"
  ```

---

## 6. Advanced Filtering Techniques

### 6.1 Searching Packet Payloads & Bytes
* **Search any packet for a plain-text string (Case-sensitive):**
  ```wireshark
  frame contains "password"
  ```
* **Case-insensitive text search using Regex (`matches`):**
  ```wireshark
  frame matches "(?i)password"
  ```
* **Search for a hexadecimal byte sequence:**
  ```wireshark
  udp contains 81:60:03
  tcp contains 4d:5a   # "MZ" header (Windows Executable/PE file transfer)
  ```
* **Filter by packet size (Frame length):**
  ```wireshark
  frame.len > 1000
  frame.len < 64
  ```

### 6.2 Regular Expressions (`matches`)
* **HTTP URIs ending with `.exe` or `.ps1`:**
  ```wireshark
  http.request.uri matches "\.(exe|ps1)$"
  ```
* **HTTP URIs ending with `gl=se`:**
  ```wireshark
  http.request.uri matches "gl=se$"
  ```

### 6.3 MAC Address & Hardware Filtering
* **Source or Destination MAC address:**
  ```wireshark
  eth.src == 00:11:22:33:44:55
  eth.dst == 00:11:22:33:44:55
  eth.addr == 00:11:22:33:44:55
  ```
* **Filter by Vendor OUI (First 3 bytes of MAC address):**
  ```wireshark
  eth.addr[0:3] == 00:06:5B
  ```
* **Exclude Broadcast traffic (`ff:ff:ff:ff:ff:ff`):**
  ```wireshark
  eth.dst != ff:ff:ff:ff:ff:ff
  ```

---

## 7. Malware, Threat Hunting & SOC Investigation Filters

Use these filters during incident response and security audits to uncover malicious activity:

| Investigation Scenario | Display Filter | What to Look For |
| :--- | :--- | :--- |
| **Port Scanning (SYN Scan)** | `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Single source IP sending SYNs to many ports. |
| **Lateral Movement (SMB)** | `smb || smb2` | Unauthorized Windows file share enumeration. |
| **Remote Execution (RPC)** | `dcerpc` | Windows service/WMI remote execution attempts. |
| **Windows Admin Ports** | `tcp.dstport in {135 139 445 3389 5985}` | RPC, NetBIOS, SMB, RDP, and WinRM connections. |
| **Data Exfiltration (POST)** | `http.request.method == "POST"` | Large outbound payloads to unknown external IPs. |
| **Executable Downloads** | `http contains "This program cannot be run in DOS mode"` | Unencrypted Windows `.exe` downloads over HTTP. |
| **Suspicious User-Agents** | `http.user_agent matches "(?i)(curl|wget|python|powershell|nmap|sqlmap)"` | Automated scripts, scanners, or C2 agents. |
| **DNS Tunneling / C2** | `dns.qry.type == 16 || frame.len > 200 && dns` | Large TXT records or abnormally long DNS queries. |
| **Failed Logins (Kerberos)** | `kerberos.error_code != 0` | Brute-force or password spraying in Active Directory. |
| **Cleartext Passwords** | `frame matches "(?i)(password|passwd|pwd|secret|token)="` | Credentials sent over unencrypted protocols. |

---

## 8. Following Streams & Conversations

Wireshark allows you to reconstruct entire conversations between two endpoints:

1. Right-click any packet belonging to the conversation.
2. Navigate to **Follow** $\rightarrow$ **TCP Stream** (or **UDP Stream** / **TLS Stream** / **HTTP Stream**).
3. Wireshark automatically applies a stream filter:
   ```wireshark
   tcp.stream == 4
   udp.stream == 2
   ```
4. You can switch the data view between **ASCII**, **Hex Dump**, **C Arrays**, or **Raw** to inspect transferred files or commands.

---

## 9. Wireshark Operators & Syntax Reference

| Operator | Alternative | Meaning | Example |
| :--- | :--- | :--- | :--- |
| `==` | `eq` | Equal to | `tcp.port == 80` |
| `!=` | `ne` | Not equal to | `tcp.port != 443` |
| `>` | `gt` | Greater than | `frame.len > 1000` |
| `<` | `lt` | Less than | `frame.len < 100` |
| `>=` | `ge` | Greater than or equal to | `ip.ttl >= 64` |
| `<=` | `le` | Less than or equal to | `tcp.window_size <= 1024` |
| `&&` | `and` | Logical AND | `tcp && ip.src == 10.0.0.1` |
| `\|\|` | `or` | Logical OR | `dns \|\| http` |
| `!` | `not` | Logical NOT | `!arp` |
| `contains` | — | Substring or byte match | `http contains "admin"` |
| `matches` | `~` | Perl-compatible Regex | `http.host matches "\.ru$"` |
| `in` | — | Set membership | `tcp.port in {80 443 8080}` |

---

## 10. Critical Wireshark Gotchas (Common Mistakes)

### ❌ Mistake 1: Using `!=` with dual-direction fields (`ip.addr`, `tcp.port`, `eth.addr`)
* **Wrong:**
  ```wireshark
  ip.addr != 10.43.54.65
  ```
  *Why it fails:* `ip.addr` matches **both** `ip.src` and `ip.dst`. If a packet is from `10.43.54.65` to `8.8.8.8`, Wireshark checks if *either* IP is not `10.43.54.65`. Since `8.8.8.8 != 10.43.54.65` is **True**, the packet still shows up!
* **Correct:**
  ```wireshark
  !(ip.addr == 10.43.54.65)
  ```
  *Always wrap the equality check in `!(...)` when excluding an IP, port, or MAC address.*

### ❌ Mistake 2: Mixing Capture Filter and Display Filter Syntax
* Typing `ip.addr == 192.168.1.1` into the **Capture Filter** box will fail (turn red) because Capture Filters require BPF syntax (`host 192.168.1.1`).
* Typing `host 192.168.1.1` into the **Display Filter** box will fail because Display Filters require Wireshark syntax (`ip.addr == 192.168.1.1`).

### ❌ Mistake 3: Filtering HTTPS payloads with `http`
* HTTPS traffic is encrypted with TLS. Using `http contains "password"` will not show HTTPS traffic. Instead, use `tls.handshake.extensions_server_name` to see the domain name in the unencrypted TLS Client Hello.
