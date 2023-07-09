Understanding the layers of a network can help us find where issues occur. It will give us better insight and direction towards figuring out a solution to implement for resolution.

Layers of OSI Model:
1. What does “OSI” stand for?
    - Open Systems Interconnection.
2. List the 7 layers of the OSI model and what each one is responsible for.
    - Physical Layer: lowest level, responsible for physical connection between devices. Transfers bits between nodes.
        - examples: Hub, Repeater, Modem Cables.
    - Data Link Layer: Ensures data transfer is error free between nodes in the Physical Layer. Passes packet coming into a network to host using MAC address.
    - Network Layer: Transfers data between hosts on different networks and finds the shortest route for transmission.
    - Transport Layer: End to end delivery of the complete message by segmenting the message and acknowledgement of successful transmission.
    - Session Layer: Establishes connections, session maintenance, authentication providing security.
    - Presentation Layer: Extracts the data received from application layer and formats it for transmission, encrypts and decrypts data.
    - Application Layer: Highest level in the model, Produces the data to be transfered over the network.
        - examples: Browsers, messenger apps.
3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
    - Hardware layers are the lower 3 layers of the model; Physical, Data Link and Network. 
    - Software Layers are the upper 3 layers of the model; Session, Presentation and Application.
    - Hardware layers have hardware components where software is just a program.
4. How can the OSI model be used in troubleshooting?
    - you can use it to eliminate part of the model to narrow down your problem to fewer layers. Also knowing what is part of each model will allow you to determine where to look to find the problem. 

What Is Wireshark and How Is It Used?
1. What is Wireshark?
    - A network protocol analyzer. It captures packets.
2. What is a packet?
    - In a typical Ethernet network packets are discrete units of data.
3. What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
    - Packet capture: grabs streams of network traffic.
    - Filtering: Allows you to filter the data so you can view what youwant rather than combing through all of it.
    - Visualization: Lets you visualize conversations and network streams.
    - Wireshark can help to understand network traffic, how communication occurs under certain protocols, and when issues occur where things went wrong. 

### Things I want to know more about:
more specifics about each layer and how the pass the data.