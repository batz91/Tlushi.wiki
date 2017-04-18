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
| 2 |Registration | Users and employees can register to the system for multiple use | Low | The user will identify itself each session| 
| 3 | Taking picture |The user can take a picture of its paycheck | Medium | The user can use the phone default camera to take the paycheck photo|
| 4 | Sending paycheck|The user can send its paycheck picture in the app| Critical | Without sending the paycheck the employers can't analyze the paycheck|
| 5 | Analyze paycheck| The software will analyze the data from the form| Critical | The employer will have to use excel tables and work manually and lose time|
| 6 | Final report | The software will create and send a final report back to the user| Critical | The user is waiting for a report on is paycheck |



## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[sds]]
- [[SDS Review Summary]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

![project logo (this one for is taken from basecamp - a project management service)](https://static.wixstatic.com/media/9bf7c4_9a35ce0918ca4a11828ada3ac827fd80.png/v1/fill/w_446,h_120,al_c,usm_0.66_1.00_0.01/9bf7c4_9a35ce0918ca4a11828ada3ac827fd80.png)
![Sequance diagram ](https://drive.google.com/open?id=0B7hpop-ol75wc3JKWWJMQmhMVEU)

### Deployment Diagrams

### CRC Cards & Class Diagrams

### Behaviour : Sequence and/or State Diagrams

### Persistence

### Non-functional Requirements

#### Security

### Initial Test Plan (optional)

### Wireframes