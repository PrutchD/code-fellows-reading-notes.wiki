System administration are the gatekeepers to networks. It is important to keep your organization protected from threats to CIA. Only allowing authorized users access to the network can help, this is why users need to be authenticated. They should also not have access to parts of the network beyond their scope, set authorization for them. Finally you should be able to track their activity in the event of an issue so you can troubleshoot the issue and see what areas of the network may also be infected with the issue. This is done by accounting.

Computer Network - AAA (Authentication, Authorization and Accounting)

1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
    - Authentication is verifying that you are who you say you are. It's like trying to buy adult beverages and they card you to verify you are of legal age.
    - Authorization is what you are allowed to do. It's like when you get your driver's liscense, the state is authorizing you to operate a motor vehicle.
    - Accounting is keeping track of what you do within the system. It's similar to your car's odemeter, it accounts for all the miles you drive.
2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
    - Mention using local database of the device as a backup to implement AAA.
3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
    - Sends authentication requests to the server which decides if access is granted based on credentials.

RADIUS Concepts

1. What are the benefits of using RADIUS for authentication and authorization?
    - Allows a company to keep a central DB for user profiles to allow remote access.
    - Provides better security via setting policy that can be administered to the central network point.
    - Easier to track usage billing.
2. What is RADIUS and what does it stand for?
    - Remote Authentication Dial-In User Service
    - Client-server protocol and software.
    - Enables remote connection to centralized network access point.
    - Provides centralized authentication services.
3. Research: What encryption algorithms does RADIUS use?
    - Shared Secret and MD5 Hashing Algorithm. 
    - This is not for all traffic, just a small portion such as passwords.
    - It is recommended to use an IPsec tunnel or other additional security measures.

### Things I want to know more about
How to incorporate RADIUS into network authentication protocols.