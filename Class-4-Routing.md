Understanding the different network settings and how they function provides the ability to pick and choose how a network will function. Depending on the situational needs networks can be set up in various ways to allow or disallow traffic. 

VirtualBox Network Settings Guide

1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
    - Not Attached mode
2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
    - Bridged adapter
3. What are the three options of promiscuous mode and what does each do?
    - Deny hides any traffic not intended for the virtual network adapter of the VM.
    - Allow Only allows traffic between network VMs.
    - Allow All has no restrictions, can see all traffic.
4. What is Port Forwarding?
    - A way to allow out of network devices access to systems within a private network.

### Things I want to know more about
I want to better understand port forwarding so I could access my lab machine behind a pfSense router inside my home network from anywhere in the world, you know, just in case I want to spend some time on a beach in Hawaii this summer and still be able to get my work done without transporting the lab kit. Highly unlikely this will happen but I would like to know for future purposes.