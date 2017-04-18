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

### Deployment Diagram
![Deployment diagram](http://i64.tinypic.com/2eygnk7.png)

### CRC Cards & Class Diagrams
![CRC Cards & Class Diagrams](http://i66.tinypic.com/29wu7iq.png)

### Behaviour : Sequence and/or State Diagrams
![sequance diagram](http://i64.tinypic.com/2irm1c.png)

### Persistence
The only data we save is the user data for login purposes and saving the final report in image format. (check necessity with the client).

### Non-functional Requirements

- The client side app will be simple to use.
- The data that is send to the DB and to the employer will be fast. (<3s)
- The final report will generate fast. (<2s)
- The final report will be easy to read.

#### Security

The software will work only with the company email which is already secured and with a DB that has the highest securities possible.

### Initial Test Plan (optional)

### Wireframes