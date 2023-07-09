

1. What is the main purpose for implementing NAT on a network?
    - Conservation of public IPs in use. Basically maps multiple private network IPs to a single public IP.
2. At what layer of the OSI model does NAT happen?
    - Layer 3.
3. What happens to packets when NAT runs out of addresses in the pool of available IPs?
    - Packets are dropped and host unreachaple ICMP message package is sent.
4. What disadvantage does using NAT pose for routers?
    - Port Number tampering.
    - Complicates tunneling protocols.
    Switching Path delays caused by Translation.