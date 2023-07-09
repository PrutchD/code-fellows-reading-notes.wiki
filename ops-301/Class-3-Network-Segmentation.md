Network segmentation is another layer of security within a network. By dividing larger networks into smaller sub-divisions it is possible to prevent the spread of a malicious attack. Segments can even create blockers past firewalls that could deter an attacker from reverting their progress to try different avenues in order to find an easier target. Understanding this will allow us to create a better more secure system.

CIDR Block Notation Explained in 2 Minutes

1. What is CIDR notation? a CIDR block?
    - CIDR notation is a representation of CIDR blocks.
    - CIDR blocks are a range of IP addresses.
2. How many octets are found in an IPv4 address?
    - 4
3. Setting binary aside and using the decimal system, what is the range of numbers found in an octet?
    - 0-255
    - all 4 octets add up to 32 bits
4. What does the final digit after the “/” represent in an IPv4 address?
    - The number of bits that are part of the network address, starting from the first octet of the IP address.
5. How many IP addresses are in the CIDR block 10.0.0.0/24?
    - Only the last octet is available so 4th octet 0-255 for a total of 256 available IP addresses.
    - Technically it is only 254 because 0 and 255 are reserved.

What Is Network Segmentation and Why It Matters?

1. In your own words, describe network segmentation.
    - Dividing different parts of a network into zones using bridges, switches or routers.
    - This is like cutting up a pie, still the same pie as a whole, just individual pieces.
2. Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?
    - I disagree because firewalls can't handle every threat. Malicious actors are changing tactics all the time and firewalls could become outdated and useless. Having anetwork segmented increases security and puts other walls in place to prevent attacks from reaching an entire system.
3. What is a screened subnet?
    - Public facing subnets such as websites for public use. These should be kept separate from internal segments to prevent malicious or inadvertent exposure.
4. Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?
    - Physical Security systems, which should also be on their own segment.

### Things I want to know more about
How communications moving toward unique APIs in more commonly use SaaS platforms are used as an attack surface, why it is becoming more common and how to prevent attacks.
