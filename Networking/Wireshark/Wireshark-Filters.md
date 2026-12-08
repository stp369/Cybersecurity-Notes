Wireshark Filter Commands – Complete Notes
![](images/1.png)
1. Introduction to Wireshark Filters
Wireshark filters are used to identify specific network packets from captured network traffic. Instead of analysing thousands of packets, we can use filters to display or capture only the traffic we are interested in.

Wireshark has two main types of filters:
1. Capture Filters
2. Display Filters
1.1 Capture Filters vs Display Filters
Capture Filter	Display Filter
Filters packets before capturing	Filters packets after capturing
Determines what traffic Wireshark records	Determines what traffic Wireshark displays
Uses BPF syntax	Uses Wireshark filter syntax
Cannot recover packets that were not captured	Can show or hide packets from the existing capture
Example: port 80	Example: tcp.port == 80

Example:
- Capture Filter: host 192.168.1.100
- Display Filter: ip.addr == 192.168.1.100

2. Capture Filters
Capture filters are applied before starting a packet capture.

They help reduce unnecessary network traffic and capture only the packets required for investigation.
2.1 Filtering by IP Address
1. Capture traffic to or from a specific IP address
host 172.18.5.4


Captures packets where 172.18.5.4 is either the source or destination.

2. Capture traffic from a specific IP address
src host 172.18.5.4


Captures only packets originating from this IP.

3. Capture traffic going to a specific IP address
dst host 172.18.5.4


Captures only packets destined for this IP.
2.2 Filtering by Network Range
4. Capture traffic from or to an entire network
net 192.168.0.0/24


Captures traffic involving IP addresses in the 192.168.0.0/24 network.

5. Capture traffic originating from a network
src net 192.168.0.0/24


6. Capture traffic destined for a network
dst net 192.168.0.0/24


Alternative subnet mask syntax:
net 192.168.0.0 mask 255.255.255.0


2.3 Filtering by Port
7. Capture DNS traffic
port 53


Captures traffic using port 53 (DNS).

8. Capture HTTP traffic
port 80


9. Capture HTTPS traffic
port 443


10. Capture SSH traffic
port 22


11. Exclude HTTP and SMTP traffic
host www.example.com and not (port 80 or port 25)


Captures traffic involving the specified host except traffic using ports 80 and 25.
2.4 Filtering by Protocol
12. Capture only IPv4 traffic
ip


13. Capture only IPv6 traffic
ip6


14. Capture only ARP traffic
arp


15. Exclude ARP and DNS traffic
port not 53 and not arp


16. Capture only TCP traffic
tcp


17. Capture only UDP traffic
udp


2.5 Filtering by Port Range
18. Capture TCP traffic within a port range
tcp portrange 1501-1549


Captures TCP packets where either the source or destination port is within the specified range.
2.6 Ethernet Filtering
19. Capture only EAPOL traffic
ether proto 0x888e


EAPOL is used in network authentication, including WPA/WPA2 enterprise authentication.

20. Exclude LLDP multicast traffic
not ether dst 01:80:c2:00:00:0e


21. Capture only unicast traffic
not broadcast and not multicast



3. Display Filters
Display filters are used after capturing network traffic.

They allow us to analyse specific packets without deleting or modifying the original packet capture.

Important
 Display filters are the filters you normally enter in the filter bar at the top of Wireshark.
3.1 Filtering by IP Address
1. Show traffic to or from a specific IP
ip.addr == 192.168.1.100


Displays packets where the IP address appears as either source or destination.

2. Show traffic from a specific IP
ip.src == 192.168.1.100


3. Show traffic going to a specific IP
ip.dst == 10.0.0.5


4. Show communication between two IP addresses
ip.addr == 192.168.1.100 && ip.addr == 10.0.0.5


Displays packets involving both specified IP addresses.

5. Exclude traffic to and from a particular IP
!(ip.addr == 192.168.1.100)


Useful when excluding a particular machine from an investigation.
3.2 Filtering by Protocol
6. Display only HTTP traffic
http


7. Display only DNS traffic
dns


8. Display only TCP traffic
tcp


9. Display only UDP traffic
udp


10. Display only ICMP traffic
icmp


11. Display only ARP traffic
arp


12. Display only TLS traffic
tls


13. Exclude ARP and DNS traffic
!(arp || dns)


This removes ARP and DNS packets from the displayed results.
3.3 Filtering by Port
14. Show TCP traffic using port 443
tcp.port == 443


15. Show TCP traffic using port 80
tcp.port == 80


16. Show traffic using destination port 443
tcp.dstport == 443


17. Show traffic using source port 443
tcp.srcport == 443


18. Show UDP traffic using port 53
udp.port == 53


19. Show HTTP traffic using a non-standard port
tcp.port != 80 && tcp.port != 443 && http


Useful for investigating HTTP traffic running on unusual ports.

4. TCP Flags and Connection Analysis
TCP flags are important when investigating network connections, port scans and suspicious activity.
4.1 TCP SYN Packets
1. Find TCP SYN packets
tcp.flags.syn == 1


SYN is used to initiate a TCP connection.

2. Find SYN packets without ACK
tcp.flags.syn == 1 && tcp.flags.ack == 0


Shows initial TCP connection requests.

Useful for identifying possible port scanning activity.

3. Find TCP ACK packets
tcp.flags.ack == 1


4. Find TCP RST packets
tcp.flags.reset == 1


RST packets are used to reset or terminate a TCP connection unexpectedly.

5. Find TCP FIN packets
tcp.flags.fin == 1


FIN is used for normal TCP connection termination.

6. Find TCP packets with PSH flag
tcp.flags.push == 1


PSH indicates that data should be pushed to the receiving application.
4.2 TCP Window Analysis
7. Find TCP packets with zero window size
tcp.window_size == 0


A zero TCP window indicates that the receiver currently cannot accept additional data.

8. Find zero-window packets excluding RST
tcp.window_size == 0 && tcp.flags.reset != 1


Useful for investigating TCP flow-control problems.

5. HTTP Traffic Analysis
HTTP filters are useful when investigating web requests, suspicious downloads, login activity and possible data exfiltration.

1. Show HTTP requests
http.request


2. Show HTTP GET requests
http.request.method == "GET"


GET requests are generally used to retrieve resources from a web server.

3. Show HTTP POST requests
http.request.method == "POST"


POST requests are commonly used to submit data to a server.

4. Filter HTTP responses
http.response


5. Search HTTP requests containing a particular URL
http.request.uri contains "login"


6. Search HTTP User-Agent containing curl
http.user_agent contains "curl"


Useful for identifying automated clients and command-line tools.

7. Search packets containing the word password
frame contains "password"


Searches packet bytes for the specified text.

8. Filter HTTP traffic containing a particular string
http contains "admin"



6. DNS Traffic Analysis
DNS is used to translate domain names into IP addresses.

During security investigations, DNS analysis can help identify suspicious domain lookups and potential Command and Control (C2) communication.

1. Show all DNS packets
dns


2. Show DNS queries
dns.flags.response == 0


3. Show DNS responses
dns.flags.response == 1


4. Filter DNS queries for a particular domain
dns.qry.name == "example.com"


5. Find failed DNS responses
dns.flags.rcode != 0


Useful for investigating failed domain resolution.

7. TLS / HTTPS Traffic Analysis
HTTPS encrypts application data, but some connection information can still be visible during the TLS handshake.

1. Show TLS Client Hello packets
tls.handshake.type == 1


Client Hello is the initial TLS handshake message sent by a client.

2. Show TLS Server Hello packets
tls.handshake.type == 2


3. Filter by TLS Server Name (SNI)
tls.handshake.extensions_server_name contains "example"


SNI can reveal the requested hostname during the TLS handshake when it is visible.

4. Show TLS traffic using port 443
tcp.port == 443 && tls



8. Advanced Display Filters
8.1 Searching Packet Contents
1. Search for a specific word
frame contains "password"


2. Search for a hexadecimal byte sequence
udp contains 81:60:03


3. Search for a particular SIP To header
sip.To contains "a1762"


8.2 Regular Expression Filtering
The matches operator allows searching using regular expressions.

Example: Find HTTP requests whose URI ends with gl=se
http.request.uri matches "gl=se$"


Here, $ represents the end of the string.
8.3 MAC Address Filtering
1. Show packets from a particular MAC address
eth.src == 00:11:22:33:44:55


2. Show packets going to a particular MAC address
eth.dst == 00:11:22:33:44:55


3. Show packets from or to a particular MAC address
eth.addr == 00:11:22:33:44:55


4. Filter by manufacturer OUI
eth.addr[0:3] == 00:06:5B


OUI (Organizationally Unique Identifier) identifies the manufacturer portion of a MAC address.

9. Malware and Suspicious Activity Detection
These filters can help identify suspicious network behaviour during packet analysis.
9.1 Port Scanning Detection
tcp.flags.syn == 1 && tcp.flags.ack == 0


Identifies initial TCP connection attempts.

If one source IP sends SYN packets to many destination ports, it may indicate port scanning.
9.2 Suspicious SMB Traffic
smb || smb2


Displays SMB traffic, which is commonly used for Windows file sharing.

Useful when investigating suspicious SMB connections or lateral movement.
9.3 Suspicious RPC Traffic
dcerpc


Displays DCE/RPC traffic, which is commonly used by Windows services.
9.4 Suspicious Connections to Common Windows Ports
tcp.dstport == 135 || tcp.dstport == 445 || tcp.dstport == 1433


Displays connections to:
Port	Service
135	MS RPC
445	SMB
1433	Microsoft SQL Server

These ports are commonly used by Windows services and may be targeted during network attacks.
9.5 Identify Possible Data Exfiltration
http.request.method == "POST"


Helps identify HTTP requests that submit data to a server. However, not every POST request is malicious.
9.6 Detect TCP Retransmissions
tcp.analysis.retransmission


Displays TCP retransmissions.

To exclude retransmissions:
!tcp.analysis.retransmission


Retransmissions may indicate packet loss, congestion or network problems.

10. Following Network Conversations
One of the most useful Wireshark features is Follow TCP Stream.

Steps:
1. Select a TCP packet.
2. Right-click the packet.
3. Select Follow.
4. Select TCP Stream.
Wireshark displays the complete TCP conversation between the communicating endpoints, where the payload is available for decoding.

Example filter:
tcp.stream == 4


Displays packets belonging to TCP stream number 4.

You can also use:
udp.stream == 2


To display packets belonging to UDP stream number 2.

11. Important Wireshark Operators
These operators help combine multiple conditions in a single filter.

| Operator | Meaning | Example |
|---|---|---|
| == | Equal to | tcp.port == 80 |
| != | Not equal to | tcp.port != 443 |
| > | Greater than | frame.len > 1000 |
| < | Less than | frame.len < 100 |
| >= | Greater than or equal | frame.len >= 500 |
| <= | Less than or equal | frame.len <= 1000 |
| && | AND | tcp && ip |
| || | OR | tcp || udp |
| ! | NOT | !arp |
| contains | Search for content | http contains "admin" |
| matches | Regular expression | http.request.uri matches "login" |
AND vs OR vs NOT
AND (&&)

Both conditions must be true.
ip.addr == 192.168.1.10 && tcp.port == 80


Shows TCP port 80 traffic involving the specified IP.

OR (||)

At least one condition must be true.
dns || http


Shows DNS or HTTP traffic.

NOT (!)

Excludes the specified condition.
!arp


Hides ARP packets.

12. Important Wireshark Gotchas
One important concept when using Wireshark filters is the difference between ip.addr, ip.src and ip.dst.

For example:
ip.addr == 10.43.54.65


This is equivalent to:
ip.src == 10.43.54.65 || ip.dst == 10.43.54.65


Both source and destination addresses are checked.

Incorrect way to exclude an IP:
ip.addr != 10.43.54.65


This does not reliably exclude all packets involving that IP because Wireshark evaluates the source and destination fields separately.

Correct way:
!(ip.addr == 10.43.54.65)


This excludes all packets where the specified IP appears as either source or destination.

The same concept is important when filtering TCP ports, UDP ports and MAC addresses.

13. Quick Reference – Most Useful Wireshark Filters
These are some of the most frequently used filters during network troubleshooting, SOC analysis and cybersecurity investigations.

| Purpose | Display Filter |
|---|---|
| All HTTP | http |
| All HTTPS/TLS | tls |
| All DNS | dns |
| All TCP | tcp |
| All UDP | udp |
| All ICMP | icmp |
| All ARP | arp |
| Specific IP | ip.addr == 192.168.1.10 |
| Source IP | ip.src == 192.168.1.10 |
| Destination IP | ip.dst == 192.168.1.10 |
| Port 80 | tcp.port == 80 |
| Port 443 | tcp.port == 443 |
| DNS queries | dns.flags.response == 0 |
| DNS responses | dns.flags.response == 1 |
| TCP SYN | tcp.flags.syn == 1 |
| TCP SYN without ACK | tcp.flags.syn == 1 && tcp.flags.ack == 0 |
| TCP RST | tcp.flags.reset == 1 |
| TCP FIN | tcp.flags.fin == 1 |
| HTTP GET | http.request.method == "GET" |
| HTTP POST | http.request.method == "POST" |
| HTTP requests | http.request |
| TLS Client Hello | tls.handshake.type == 1 |
| TCP retransmission | tcp.analysis.retransmission |
| TCP zero window | tcp.window_size == 0 |
| Exclude ARP and DNS | !(arp || dns) |
| Search password | frame contains "password" |
| Specific TCP stream | tcp.stream == 4 |
| Specific UDP stream | udp.stream == 2 |

14. Practical SOC Investigation Examples
Here are some examples of how you can combine filters during real-world network investigations.
Investigation	Filter
Identify possible port scans	tcp.flags.syn == 1 && tcp.flags.ack == 0
Investigate suspicious DNS queries	dns.flags.response == 0
Investigate HTTP POST requests	http.request.method == "POST"
Find connections to SMB	tcp.port == 445
Investigate RPC connections	tcp.port == 135
Identify failed DNS queries	dns.flags.rcode != 0
Investigate TLS handshakes	tls.handshake.type == 1
Find TCP connection resets	tcp.flags.reset == 1
Identify retransmissions	tcp.analysis.retransmission
Exclude broadcast noise	!eth.dst == ff:ff:ff:ff:ff:ff


15. Important Points to Remember
1. Capture Filters decide which packets Wireshark records.
2. Display Filters decide which captured packets Wireshark shows.
3. Capture filters use BPF syntax, whereas display filters use Wireshark-specific syntax.
4. ip.addr checks both source and destination IP addresses.
5. ip.src checks only the source IP.
6. ip.dst checks only the destination IP.
7. && means AND, || means OR, and ! means NOT.
8. TCP SYN packets can help identify connection attempts and possible port scanning.
9. DNS analysis can help identify suspicious domain lookups.
10. TLS Client Hello may reveal SNI information, even when application data is encrypted.
