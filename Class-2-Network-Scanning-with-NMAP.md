Port scanners provide another tool in our box for diagnosing networks and connectivity issues. By knowing some common ports and how to test their connectivity we can better diagnose issues in a network and find faster resolutions.

What is a Port Scanner and How Does it Work?
1. What is a port? Describe it with an analogy that would help a family member understand.
    - A port is basically a connection point for data transfer. It is just like an old phone line, when you connect to it you can send and receive phone calls.
2. What does a port scanner send to a port to check the current status?
    - Connection requests are sent looking for one of 3 status options listed in the next question.
3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.
    - Open or accepted which means it is available for a connection.
    - Closed or Not Listening which means the port is already in use.
    - Filtered, Dropped or Blocked which means there is no response from the computer.
4. What is the difference between TCP and UDP?
    - TCP, Transmission Control Protocol, is a connection based protocol and is slower but more reliable and provides complete data delivery.
    - UDP, User Diagram Protocol, is a connectionless protocol and is less reliable but faster. Usually used for voice or video.

Common Ports
1. List and describe the ports used for the following:
- Telnet
    - telecommunication network protocol communicates over TCP port 23, lets you view console information from a remote device.
- SSH
    - Secure Shell communicates over TCP port 22, encrypted secure console access.
- DNS
    - Domain Name System communicates over port 53 usually using UDP, but sometimes TCP, converts web server names to IP addresses.
- SMTP
    - Simple Mail  Transfer Protocol communicates over TCP port 25 unless it is encrypted then it use TCP port 587, used to send email.
- HTTP
    - Hypertext Transfer Protocol communicates over TCP port 80 and is used to communicate with web servers.
- HTTPS
    - Hypertext Transfer Protocol Secure communicates over TCP port 80 and is used to communicate securely with web servers.
- RDP
    - Remote Desktop Protocol communicates over TCP port 3389 and is a secure communication protocol used for remote operations to other computers.
- Ping
    - Does not use TCP or UDP ports, used to test if an IP exists and can accept requests.

### Things I want to know more about
Stealth Scanning, techniques and why it would be used outside of malicious purposes.