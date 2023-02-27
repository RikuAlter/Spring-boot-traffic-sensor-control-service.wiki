# Traffic Control Service 
 
Welcome to the Spring Boot Traffic Control Service wiki!
The [Spring Boot Traffic Control repository](https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service) hold a distributed micro-service architecture whose goal is to replace a monolithic traffic control system. Below, is defined the agenda and solution approach for this architecture.

## Problem Statement
We were provided with a monolithic traffic control system architecture(refer to image below) and our goal is to replace the monolithic system with a distributed micro-service system which will allow real time data monitoring from the traffic pole sensors.

<p align="center">
<img src="https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service/blob/main/wiki-artifacts/img/MonolithicTC.png">
</p>

We were proposed a basic structure for our distributed micro-service application to perform the traffic control service.
Below is schematic overview of the requested spring-based micro-service architecture.

<p align="center">
<img src="https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service/blob/main/wiki-artifacts/img/Distributed%20Microservice%20Simple%20Architecture.png">
</p>

## Solution Approach
Considering the topology above as the foundation, we introduced further features to enhance the overall application and make it suitable for a real-world implementation by adding services such as Apache Kafka for event-driven database update and error reporting email service among other features which are thoroughly described in this wiki.

Please find the schematic overview of the final spring based architecture we developed for the purpose of real time traffic control.

<p align="center">
<img src="https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service/blob/main/wiki-artifacts/img/Distributed%20Microservice%20Architecture.png">
</p>

### Brief Overview of the solution
In a real world scenario, the "Pole" will be a physical entity which will be running a sensor whose job would be to toggle between the different valid signal states (Red, Green, Yellow). Additionally, this sensor would have an up-link to the global or a virtual sub-network to communicate with the different micro-services. However, for the purpose of this project we will consider the "Pole" or "Sensor" to be an abstract concept/an API gateway/endpoint.

There are 3 key micro-services running in parallel according to our application topology, these are:
* [The Sensor Data Receiver](https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service/wiki/Sensor-Data-Receiver) - This service validates the sensor data by checking for any anomaly in the generated state and passes the value over to an Apache Kafka topic if it is deemed valid. Otherwise it logs an error in a error-logging database.
* [The Sensor Data Controller](https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service/wiki/Sensor-Data-Controller) - The purpose of this service is to update the latest states of the sensors to a database and allow access/update to the data to any visual UI layer via its endpoints. 
* [The Error Reporting Service](https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service/wiki/Error-Reporting-Service) - This service accesses the error logging database and allows sending mails to proper broker to fix the sensor/application, depending on the type of error captured.


