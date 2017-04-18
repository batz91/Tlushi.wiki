# SDS - Software Design Specification

## Introduction Document Goals

- Planing the system correctly and efficiently.
- Dividing code to organized structure.
- Keeping our project modular.
- Priority arranging using risks and demands charts.
- Help focus on specific problems.

### Main Product Features & Capabilities

|   | Capability | Description| Risk Level | Risk Description|
|---|----------|--------|-----|----|
| 1 | Log In | Tlushi employers and users can login to the system with premissions | Medium | The only necessary detail is the user email therefore we can request the user to enter email each session|    
| 2 | User registration | Users can register to the system for multiple use | Low | the user will identify itself each session| 
| 3 | Taking paycheck picture in the app | Medium | The user can use the phone default camera to take the paycheck photo|
| 4 | Sending paycheck picture in the app | Critical | Without sending the paycheck the employers can't analyze the paycheck|
| 5 | analyze the paycheck automatically | Critical | The employer will have to use excel tables and work manually and lose time|
| 6 | Create and send final report back to user | Critical | The user is waiting for a report on is paycheck |



## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[sds]]
- [[SDS Review Summary]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

### Deployment Diagrams

### CRC Cards & Class Diagrams

### Behaviour : Sequence and/or State Diagrams

### Persistence

### Non-functional Requirements

#### Security

### Initial Test Plan (optional)

### Wireframes