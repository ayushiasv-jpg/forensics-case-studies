# Case Study: Network Traffic Analysis

**Objective:** Identify DNS, HTTP and ICMP activity in a capture
of traffic I generated on my own Kali virtual machine.

**Evidence:** network.pcapng (38 packets)

**SHA-256:**
`ead57e643a2997fde421d224d8ed98ec2889821b87676cfb1bdf57d2f19607c7`

**Tool:** Wireshark

## Findings
- **DNS:** 192.168.191.129 queried 192.168.191.2 (port 53) for
  example.com. Answers included 172.66.147.243 and 104.20.23.154.
- **HTTP:** GET / was sent to 104.20.23.154 (TCP port 80). The
  server replied 200 OK after about 101 ms.
- **ICMP:** 4 echo requests to 172.66.147.243 received 4 replies.
  Round trips were about 83 to 462 ms.

## Conclusion
The capture shows the name lookup, followed by web and ping
traffic to addresses returned by DNS.

## Limitations
A short, self-generated capture. HTTP is unencrypted, so most
HTTPS content would not be readable this way.

## Screenshots
![DNS](dns.png)
![HTTP](http.png)
![ICMP](icmp.png)
