## Overview
RunBotics application's architecture consists of the following packages:
- orchestrator
- orchestrator-ui
- scheduler
- desktop

### Orchestrator
The orchestrator package is a Java Spring Boot application that handles:
- User login and register
- CRUD for most application resources

### Orchestrator-ui
The orchestrator-ui package is a User Interface application written in Next.js.

### Scheduler
The scheduler package is Nest.js application that handles everything related to process execution.

### Desktop
The desktop package is a Nest.js application that performs operations based on a user-specified BPMN diagram.

## Graph
![Graph](https://github.com/runbotics/runbotics/assets/44121335/26e8b0dd-4524-4a64-bcbd-84bc470ed9e7)


In the development environment `orchestrator-ui` package is a proxy for all incoming requests to `orchestrator` and `scheduler` package.

In the production environment, it is designed to include an HTTP proxy server like **Nginx** into your application stack.


## Simple Services Flows
### Scheduler
![Scheduler flow](https://github.com/runbotics/runbotics/assets/44121335/903009b3-9be6-414d-aeda-2deac1db208a)

### Desktop
![Desktop flow](https://github.com/runbotics/runbotics/assets/44121335/08c1f4cf-fc3f-4138-b0aa-4eb27367c030)
