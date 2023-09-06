Knowing about sniffing is crucial in cybersecurity because it helps professionals understand the tactics employed by malicious actors to intercept and steal sensitive data from networks. By understanding how sniffing attacks work, cybersecurity experts can implement effective defensive measures, such as encryption, intrusion detection systems, and secure network configurations, to mitigate the risks associated with data interception. Additionally, awareness of sniffing techniques is essential for incident detection and response, allowing organizations to identify and neutralize potential threats promptly.

1. Explain a Sniffing attack using non-technical terms.
    - A sniffing attack is like someone eavesdropping on a private conversation without your knowledge or permission. In the digital world, it means a person or a program secretly listening to the communication between your computer or device and another, like a website or a server. They can "sniff" or capture the information being sent, like passwords or personal messages, for malicious purposes. It's like someone intercepting your mail before it reaches its destination, except in the digital realm.
2. What are the two types of sniffing attacks and what are some pros and cons of each approach?
    - Passive Sniffing: In passive sniffing attacks, the attacker simply observes the data traffic on a network without actively interacting with it. They listen to the data packets being sent between devices and capture the information being transmitted.
        - Pros:
            - Stealthy: Passive sniffing is harder to detect because the attacker doesn't actively inject traffic into the network.
            - Low risk: Since the attacker isn't actively engaging with the network, there's less chance of being caught.
        - Cons:
            - Limited access: The attacker can only capture data that is transmitted in an unencrypted or weakly encrypted form, limiting the scope of sensitive information they can obtain.
            - No control: They have no control over the network or the data flow, so they can't manipulate or modify the traffic.
    - Active Sniffing: Active sniffing attacks involve the attacker actively participating in the network traffic. This can include sending forged packets, manipulating data, or actively trying to disrupt network communication.
        - Pros:
            - More control: Active sniffers have the ability to manipulate network traffic, making it easier to target specific information or launch more complex attacks.
            - May work on encrypted data: In some cases, active sniffers can target encrypted data by exploiting vulnerabilities in the encryption process or using other attack techniques.
        - Cons:
            - Higher risk: Active sniffing is riskier as it involves interacting with the network, making it more likely to be detected by security measures or network administrators.
            - Legal issues: Active sniffing is often illegal and can result in severe consequences if caught.
            - Increased chance of disruption: By actively interfering with network traffic, there's a greater risk of disrupting legitimate communication and causing network issues.
3. How does encryption protect traffic against sniffing attacks?
    - Encryption protects traffic against sniffing attacks by converting the data being transmitted into a scrambled or unreadable format. When data is encrypted, it is transformed into ciphertext using a mathematical algorithm and an encryption key. Only someone with the correct decryption key can decipher and access the original data.

### Things I want to know more about
- Various sniffing tools and techniques employed by both attackers and security professionals. Understand how they work, their capabilities, and how to detect and counteract them.