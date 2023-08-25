Preventing Cross-Site Scripting (XSS) attacks is crucial for cybersecurity because XSS vulnerabilities allow attackers to inject malicious scripts into websites, potentially leading to unauthorized access, data theft, and compromise of sensitive information. By implementing robust security controls and best practices to mitigate XSS risks, organizations can protect their users' data, maintain trust, and prevent significant financial and reputational damage resulting from successful attacks.

1. Explain how a cross-site scripting attack works in non-technical terms.
    - cross-site scripting is like someone leaving a seemingly harmless note on a community bulletin board, but that note contains a hidden instruction that tricks other people's browsers into doing things they shouldn't. It's a way for sneaky folks to take advantage of websites and potentially steal information from unsuspecting visitors.
2. What are the three types of XSS attacks?
    - Stored (Persistent) XSS
    - Reflected (Non-Persistent) XSS
    - DOM-based (Document Object Model) XSS
    - These attacks are all variations of the same underlying concept—using insecure input to inject malicious scripts into web pages, which then get executed by unsuspecting users' browsers.
3. If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
    - Impersonate or masquerade as the victim user.
    - Carry out any action that the user is able to perform.
    - Read any data that the user is able to access.
    - Capture the user's login credentials.
    - Perform virtual defacement of the web site.
    - Inject trojan functionality into the web site.
4. What are some security controls that can be implemented to prevent XSS attacks?
    - Input Validation and Sanitization
    - Output Encoding
    - Content Security Policy (CSP)

### Things I want to know more about
- Balancing usability and security when implementing controls.
- Employing automated security testing tools to identify XSS vulnerabilities.