Access behavior analysis, as used by AWS GuardDuty and other cybersecurity tools, is crucial to cybersecurity because it helps detect and mitigate potential threats and security breaches in real-time. By monitoring and analyzing user and entity behavior, organizations can identify suspicious activities, unauthorized access attempts, and insider threats, allowing them to respond promptly to security incidents, protect critical assets, and maintain the integrity and confidentiality of their digital infrastructure. Understanding and acting upon access behavior is a key aspect of proactive defense, enhancing the overall security posture and resilience against evolving cyber threats.

1. What are some of the IoCs that GuardDuty can detect?
    - Detection of unauthorized login attempts or access to AWS resources.
    - Detection of API calls originating from known malicious IP addresses.
    - Identification of EC2 instances that are exhibiting signs of compromise, such as communication with known malicious hosts or domains.
2. What are some of the data sources which GuardDuty can use?
    - CloudTrail logs to monitor and detect suspicious API activity, unauthorized access, and other potentially malicious actions.
    - VPC Flow Logs to detect unusual traffic patterns, such as large data transfers, unusual port usage, or communication with known malicious IP addresses.
    - DNS query logs are analyzed to identify potential domain-based attacks and communication with malicious domains.
3. How does GuardDuty use access behavior to spot potential malicious activity?
    -  GuardDuty establishes a baseline of normal behavior for IAM users, roles, and EC2 instances within your AWS environment.
    - It uses machine learning algorithms and statistical analysis to detect deviations from the established baseline behavior.
    - GuardDuty looks for API calls that are uncommon for a specific entity or AWS service.
    - It can detect suspicious login activity, such as multiple failed login attempts from different geographic locations within a short period, which could indicate brute-force attacks.

### Things I want to know more about
- Integration and Setup
- Security Hub Integration