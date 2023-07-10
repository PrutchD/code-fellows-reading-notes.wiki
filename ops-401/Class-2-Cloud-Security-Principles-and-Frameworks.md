Understanding the different levels of abstraction will provide insight to the available included security measures provided by AWS at each level. Knowing what each level does, or does not, provide would allow for proper planning of policy and implementation regarding security measures, i.e. what is in place versus what needs to be put in place.

1. Explain the levels of abstraction in AWS to someone without a technical background.
    - The easiest way to think about this is in terms of responsibility over managed resources. Some services in AWS allow more management control by the customer where others are managed for the customer by AWS. It is all a choice of control over the resources.
2. What are the control plane and data plane responsible for in container abstraction?
    - Control Plane:
        - Responsible for managing and orchestrating containers.
        - Handles tasks related to container deployment, scaling, networking, and overall cluster management.
        - Includes components like container orchestration frameworks or container management services that allow users to define and manage containerized applications.
    - Data Plane:
        - Responsible for the actual processing and movement of data within containers.
        - Handles the runtime execution of containers and the communication between different containers or services.
        - Includes components like container runtimes that manage the lifecycle of containers and handle tasks such as resource allocation, isolation, and network connectivity.
3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
    - AWS Lambda is under the Application Services Layer.
    - Event-Driven model which allows users to run single functions.
    - Users do not have to manage infrastructure under functions they are running.

### Things I want to know more about
The cost benefit ratio comparison at the different levels.