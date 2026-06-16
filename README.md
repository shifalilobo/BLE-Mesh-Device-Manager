# BLE Mesh Device Manager

Designed and implemented a BLE Mesh Device Manager in C to simulate and manage Bluetooth Low Energy (BLE) mesh networks. Developed core modules including Node Management, Provisioning, Message Routing, Network Topology Monitoring, and Device Configuration. Verified functionality through software simulation and communication analysis.


## Overview

Designed and implemented a software-based BLE Mesh Device Manager inspired by IoT and smart lighting applications. The project focuses on understanding BLE Mesh architecture, device provisioning, message routing, network topology, and node management. The system simulates communication between multiple mesh nodes and demonstrates the principles used in scalable and self-healing wireless mesh networks.


## Project Objectives

* Understand BLE Mesh architecture and communication principles.
* Simulate provisioning and configuration of mesh devices.
* Implement message routing and network topology management.
* Analyze node communication and packet forwarding mechanisms.
* Gain practical experience with wireless mesh networking concepts.


## Key Features

### Developed a BLE Mesh Device Manager supporting:

* Device provisioning
* Node configuration
* Message transmission and reception
* Network topology management
* Packet forwarding and routing
* Broadcast and group communication
* Device status monitoring
* Logging and event handling

### Designed and integrated core modules including:

* Node Manager
* Provisioning Module
* Configuration Module
* Routing Engine
* Message Handler
* Network Monitor
* Event Logger
* Topology Manager

### Implemented network capabilities:

* Node discovery
* Device provisioning
* Group communication
* Message relaying
* Broadcast messaging
* Status monitoring

### Functional capabilities:

* Dynamic node addition
* Device configuration management
* Packet forwarding between nodes
* Network status monitoring
* Event logging and diagnostics
* Communication path analysis

## System Architecture

The BLE Mesh Device Manager consists of provisioning, configuration, routing, and monitoring modules. Devices are organized into a mesh network where messages can be relayed between nodes, enabling reliable and scalable communication.


## BLE Mesh Device Manager Architecture

<img width="2624" height="2536" alt="image" src="https://github.com/user-attachments/assets/e268caf0-c870-4b35-8d0f-79874fdeca66" />



## Core Modules

### Node Manager

Maintains information about mesh nodes and their operational states.

### Provisioning Module

Handles secure onboarding and addition of devices into the mesh network.

### Configuration Module

Manages node parameters and communication settings.

### Routing Engine

Determines message paths and handles packet forwarding between devices.

### Message Handler

Processes incoming and outgoing BLE mesh messages.

### Network Monitor

Tracks node status and overall network health.

### Event Logger

Records network events and communication activities.

### Topology Manager

Maintains information regarding network structure and connectivity.


## Network Components

The BLE mesh network consists of:

* Provisioner Node
* Relay Nodes
* Friend Nodes
* Low Power Nodes (LPN)
* End Devices


## Communication Features

### Unicast Communication

Allows communication with individual nodes.

### Group Communication

Enables multiple devices to receive the same message.

### Broadcast Communication

Allows messages to be transmitted throughout the network.

### Message Relaying

Intermediate nodes forward packets to extend network coverage.


## Directory Structure

```text
BLE-Mesh-Device-Manager
│
├── src
│   ├── node_manager.c
│   ├── node_manager.h
│   ├── provisioning.c
│   ├── provisioning.h
│   ├── routing.c
│   ├── routing.h
│   ├── message_handler.c
│   ├── message_handler.h
│   ├── network_monitor.c
│   ├── network_monitor.h
│   ├── logger.c
│   ├── logger.h
│   └── main.c
│
├── include
│
├── test
│   ├── provisioning_test.c
│   ├── routing_test.c
│   └── communication_test.c
│
├── docs
│   ├── architecture.png
│   ├── topology.png
│   ├── routing_flow.png
│   └── communication_trace.png
│
└── README.md
```


## Verification

Performed functional verification using software-based test cases to validate:

* Device provisioning
* Node discovery
* Packet forwarding
* Routing mechanisms
* Group communication
* Broadcast messaging
* Event logging
* Network monitoring


## Tools & Technologies

* C Programming
* BLE Mesh Concepts
* Embedded Systems
* Wireless Communication
* GCC
* VS Code
* Git
* GitHub


## Applications

This project architecture can be applied in:

* Smart Lighting Systems
* Home Automation
* Industrial IoT Networks
* Asset Tracking Systems
* Building Automation
* Wireless Sensor Networks


## Learning Outcomes

Through this project, I gained practical understanding of:

* BLE Mesh architecture
* Node provisioning mechanisms
* Device configuration and management
* Message routing techniques
* Group and broadcast communication
* Packet forwarding concepts
* Network topology management
* Wireless communication protocols


## Outcome

Successfully demonstrated the operation of a BLE Mesh Device Manager and gained hands-on experience in BLE mesh networking, device provisioning, packet routing, network monitoring, and wireless communication concepts. This project strengthened practical knowledge of BLE Mesh architecture commonly used in IoT and smart device applications.


## Future Enhancements

The following features can be incorporated to further enhance the system:

* Secure provisioning
* Encryption and authentication
* Friend node support
* Low Power Node (LPN) support
* Mesh heartbeat monitoring
* Mobile application interface
* Real-time topology visualization
* Node failure recovery
* STM32 and ESP32 hardware implementation
* Integration with MQTT and cloud platforms

