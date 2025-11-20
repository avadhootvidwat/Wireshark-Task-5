Task 5 – Capture and Analyze Network Traffic Using Wireshark
1. Objective

The objective of this task is to capture live network traffic using Wireshark and analyze different network protocols such as ICMP, DNS, TCP, and HTTP/HTTPS. This helps in understanding how packets flow across a network and how to use Wireshark for troubleshooting.

2. Tools Used

-Wireshark 4.x
-Windows Command Prompt (CMD)
-Web Browser (Chrome/Edge)
-Operating System: Windows 11

3. Steps Performed

-Installed Wireshark and selected Npcap during installation.

-Opened Wireshark and selected the active Wi-Fi network interface.

-Clicked Start Capture to begin capturing live traffic.

-Generated traffic by:

--Running ping google.com in CMD (ICMP packets)

--Opening websites (HTTP/HTTPS traffic)

-Stopped capture using the red square button.

-Applied the following filters to analyze different protocols:

icmp → Ping packets

dns → Domain name lookups

tcp → TCP connections

http → Web traffic (if any unencrypted pages are loaded)

-Saved the packet capture as:

wireshark_task5.pcapng

-Prepared this README.md as part of the submission.

4. Protocols Identified
A. ICMP (Internet Control Message Protocol)

Used for ping requests and replies.

Filters used:

icmp
icmp.type == 8  (echo request)
icmp.type == 0  (echo reply)

B. DNS (Domain Name System)

Converts website names (e.g., google.com) into IP addresses.

Filter used:

dns

Observed DNS query and response packets.

C. TCP (Transmission Control Protocol)

Connection-oriented protocol.

Observed SYN, SYN-ACK, ACK packets (3-way handshake).

Filter used:

tcp

D. HTTP/HTTPS

HTTPS traffic was encrypted, but connections were visible.

Filter used:

http

(Visible only when accessing an unencrypted website)

5. Observations

-DNS requests always occur before accessing any website.

-ICMP packets clearly showed echo requests and replies.

-TCP handshake packets were visible when opening new websites.

-HTTPS content cannot be read without certificates, but packet flow is visible.

6. Summary

This task helped in understanding:

-How to capture real-time packets in Wireshark

-How different protocols appear in packet form

-How filtering helps in isolating specific traffic

-Basic network troubleshooting and analysis skills

-Wireshark is a powerful tool for analyzing network communication and understanding how devices communicate over the internet.
