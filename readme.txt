Wireshark Packet Capture Analysis

Overview
This project demonstrates capturing and analyzing network traffic using Wireshark. The experiment identifies multiple protocols such as DNS, TCP, and HTTP. Screenshots of the packet analysis are provided for better understanding. The `.pcap` file contains real browsing and communication traffic.

---

Steps Performed
1. Installed Wireshark on the system.
2. Started packet capture on the active network interface.
3. Generated traffic by visiting websites and sending ping requests.
4. Stopped capture after approximately one minute.
5. Applied protocol filters (`dns`, `tcp`, `http`) to focus on specific types of packets.
6. Analyzed at least three different protocols in detail.
7. Exported the capture as a `.pcap` file for documentation and sharing.

---

Protocols Observed

1. DNS (Domain Name System)
- Resolves domain names into IP addresses.  
- Example:
  - Query: `telegram.com`
  - Response: IPv6 `2404:6800:4007:80d::200e`.

---

2. TCP (Transmission Control Protocol)
- Establishes reliable, connection-oriented communication between devices.  
- Example:
  - TCP handshake between local machine and remote server on port 443.
  - Multiple SYN and ACK packets observed during session setup.

---

3. HTTP (HyperText Transfer Protocol)
- Used for transmitting web content.  
- Example:
  - POST request to `/userinfo.php` with form data:
    - `uname`: `chikku`
    - `pass`: `puttu`
  - GET request to `/login.php`.
  - Response with status **200 OK** and **302 Found** (redirection).

---

Exporting the Capture
-The captured packets were saved using Wireshark’s save Capture As feature.
-File format:`pcapng` (Wireshark default).
-Compression option:Uncompressed for maximum compatibility.

---

Key Observations
-Sensitive data exposure: HTTP traffic revealed **plaintext** login credentials.
-Encrypted communication: HTTPS/TLS traffic was secure and unreadable.
-Multiple IP resolutions: DNS returned multiple IPs for the same domain.


Tools Used
Wireshark – For capturing and analyzing network packets.

