# Questions
What problem shall the new tool solve?

Where and how shall it run? 
What are the (possible) platforms for the Hive and the Drones?
- Local Machine
- Remote Machines
- Virtual Machines
- Containers
- Kubernetes

How shall the Hive and Drones communicate?
- Message Queues (like RabbitMQ) ?
- REST API ?

How shall the results be provided/returned?

# User Stories

# Architecture

There is the "Hive" and the "Drones".
The Hive shall
- process the initial the test job
- serve/merging the test results after execution
- monitor progress of test job
- start up Drones
- Distribute the tests to Drones
- offer rerun of failed tests

The Drones shall  
- run a Robot Framework environment with all needed dependencies
- execute tests


# Technologies

- Python
- Robot Framework (API)
- FastAPI/Flask/Pyramid/.. ?
- RabbitMQ? Redis?
- Docker
- Kubernetes

# Challenges