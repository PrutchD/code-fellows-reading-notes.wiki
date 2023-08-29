Burp Suite holds a pivotal role in cybersecurity due to its ability to uncover vulnerabilities in web applications, aiding in secure software development, penetration testing, and educating professionals about real-world threats.

1. Explain how Burp Suite allows us to analyze web application traffic.
    - Burp Suite intercepts web traffic between clients (e.g., browsers) and servers. It lets you:
        - Modify incoming requests before they reach the server.
        - Inspect server responses to identify vulnerabilities.
        - Use tools like Repeater to resend requests with changes.
        - Automate testing with the Intruder tool for vulnerabilities.
        - Passively and actively scan for security issues.
        - Analyze randomness of tokens with the Sequencer tool.
        - Detect hidden interactions using Collaborator.
        - Generate detailed reports for sharing with teams.
2. What does the Repeater tool allow us to do with requests?
    -  Allows you to interactively modify and replay intercepted HTTP requests to a web application server. Examples of repeater tool use:
        - Request Modification
        - Payload Testing
        - Parameter Tampering
3. Why might this be a useful tool for an attacker?
    - Exploiting Weakness: Attackers can misuse Repeater to exploit security weaknesses in websites.
    - Unauthorized Access: They can alter requests to access websites without permission.
    - Session Theft: Attackers manipulate sessions to pretend to be authorized users.
    - Skipping Logins: Changing data in requests lets them bypass login screens.
    - Finding Weaknesses: Attackers replay requests to find hidden vulnerabilities.
    - Stealing Data: Requests can be tampered with to grab private information.
    - Disrupting Workflows: Attackers mess up processes like payments to their advantage.
    - Guessing Passwords: Repeater helps attackers try multiple passwords until they succeed.

### Things I want to know more about
- Custom Payload testing via the repeater tool