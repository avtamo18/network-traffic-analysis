# Network Traffic Analysis with Wireshark

## Objective

The objective of this project was to capture and analyze real network traffic using Wireshark.

I generated different types of network traffic from my Kali Linux machine and analyzed the packets to understand how common network protocols behave.

The analysis focused on ICMP, ARP, DNS, TCP, and HTTP traffic.

## Environment

- Kali Linux
- Oracle VirtualBox
- Network Interface: eth0
- Wireshark

## Tools Used

- Wireshark
- ping
- nslookup
- curl

## Traffic Analysis

### 1. ICMP Ping Analysis

I generated ICMP traffic by sending ping requests to the Google DNS server at 8.8.8.8.

In Wireshark, I identified ICMP Echo Request packets sent from my Kali Linux machine and Echo Reply packets returned from 8.8.8.8.

I also observed ARP traffic used to identify the MAC address of the network gateway before the external traffic was sent.

![ICMP Ping Analysis](evidence/01_icmp_ping_analysis.png)

### 2. DNS Query Analysis

I used nslookup to generate a DNS request for google.com.

In Wireshark, I identified the DNS query sent from my Kali Linux machine to the DNS server.

The traffic showed DNS requests for address information associated with the domain.

![DNS Query Analysis](evidence/02_dns_query_analysis.png)

### 3. DNS Response Analysis

I analyzed the response returned by the DNS server.

The DNS response contained an A record that resolved google.com to an IPv4 address.

I also identified the DNS response status and TTL information.

![DNS Response Analysis](evidence/03_dns_response_analysis.png)

### 4. TCP 3-Way Handshake

I generated HTTP traffic using curl and analyzed the TCP connection establishment process.

I identified the three packets used to establish the connection:

1. SYN
2. SYN-ACK
3. ACK

The first SYN packet showed that my Kali Linux machine initiated the TCP connection.

![TCP 3-Way Handshake](evidence/04_tcp_handshake.png)

### 5. HTTP GET Request

After the TCP connection was established, I analyzed the HTTP request.

I identified a GET request sent from the client to the web server.

The packet contained information such as the requested resource, Host header, and User-Agent.

Because the traffic used HTTP instead of HTTPS, the HTTP request information could be inspected directly in Wireshark.

![HTTP GET Request](evidence/05_http_get_request.png)

### 6. HTTP 200 OK Response

I analyzed the HTTP response returned by the server.

The server returned the status code:

HTTP/1.1 200 OK

This indicated that the HTTP request was successfully received and processed by the server.

The response also contained HTTP headers and HTML content.

![HTTP 200 OK Response](evidence/06_http_200_response.png)

## Key Findings

During the investigation I was able to identify:

- ARP communication with the network gateway
- ICMP Echo Request and Echo Reply traffic
- DNS queries and responses
- DNS A record resolution
- TCP connection establishment using the 3-way handshake
- HTTP GET requests
- HTTP 200 OK responses
- Source and destination IP addresses
- Source and destination ports

## What I Learned

This project helped me improve my understanding of how network communication appears at the packet level.

I practiced using Wireshark display filters and learned how to identify the source and destination of network traffic.

I also gained practical experience analyzing ICMP, DNS, TCP, and HTTP traffic and understanding the relationship between these protocols during normal network communication.

These skills are useful for network troubleshooting and SOC investigations where packet analysis can help identify suspicious or abnormal activity.

## Disclaimer

This project was performed in my personal lab environment for educational purposes only.
