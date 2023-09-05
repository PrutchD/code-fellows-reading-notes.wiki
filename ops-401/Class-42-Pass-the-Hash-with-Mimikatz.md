Mimikatz is important to cybersecurity as it serves as a case study and testing tool for understanding credential theft techniques employed by cyber attackers. Security professionals use it in controlled environments for red team exercises and incident response to assess and strengthen their defenses.

1. Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
    - Pass-the-Hash (PtH):
        -  In Windows, user passwords are hashed and stored as a password hash in the system. Instead of stealing the actual password, Mimikatz extracts these password hashes from memory. Attackers can then use these hashes to authenticate as the compromised user without knowing the plaintext password. This technique allows attackers to access resources on the network as the compromised user, and it's particularly effective because it doesn't require knowledge of the actual passwords.
    - Pass-the-Ticket (PtT):
        -  Pass-the-Ticket is a technique that involves the theft and reuse of Kerberos tickets, which are used for authentication in Windows environments. Mimikatz can extract Kerberos tickets from memory and then use them to authenticate to services or systems as the compromised user. This technique allows attackers to maintain persistence and move laterally within a network without the need for plaintext credentials.
    - Pass-the-Cache (PtC):
        - This technique involves the extraction of cached credentials stored on a Windows system. Windows caches credentials to allow users to log in offline. Mimikatz can retrieve these cached credentials from memory or the Security Account Manager database. Once obtained, attackers can use these credentials to access the system or impersonate users.
    - Pass-the-Key (PtK):
        - Pass-the-Key is a technique that allows attackers to steal cryptographic keys used for authentication and encryption. Mimikatz can extract Kerberos Ticket Granting Ticket keys and other cryptographic keys from memory. With these keys, attackers can impersonate users and decrypt sensitive data on the network.
    - Pass-the-Cert (PtC):
        - Pass-the-Cert involves the extraction and abuse of X.509 certificates used for authentication in Windows environments. Mimikatz can retrieve certificates and private keys from the Windows certificate store or memory. Attackers can then use these certificates to authenticate to services and systems, potentially gaining unauthorized access.
    - Pass-the-Lsa (PtL):
        - Pass-the-Lsa is a technique used to extract information from the Local Security Authority subsystem in Windows. It can reveal various secrets, including plaintext passwords, PINs, and other sensitive data stored by Windows. By compromising the LSA, attackers can access a wide range of credentials and information.
2. What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
    - Restrict admin privileges.
        -  Limiting the number of accounts with administrative privileges can reduce the attack surface for Mimikatz-based attacks. Attackers often target privileged accounts because they provide access to critical systems and data. By following the principle of least privilege, you can minimize the risk associated with credential theft.
    - Disable password-caching.
        - Disabling password caching involves configuring Windows systems to not store password hashes in memory or the SAM database. When password caching is disabled, the system doesn't keep these credentials readily available for attackers to extract using Mimikatz.
    - Turn off debug privileges.
    - Configure additional local security authority (LSA) protection.

### Things I want to know more about
- Different credential theft techniques beyond Mimikatz.