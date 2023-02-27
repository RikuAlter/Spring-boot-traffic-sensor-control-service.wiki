# Purpose
The Sensor Data Receiver(referred to as SDR from here on) in our architecture receives a payload from a physical/virtual traffic pole sensor. This data is then validated by the service and passed over to Apache Kafka under a proper topic in case of successful validation. In case, the data is faulty or if Kafka Services are unreachable, then the data is logged into a error logging database. 

# Schematic Overview

<p align="center">
<img src="https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service/blob/main/wiki-artifacts/img/Spring%20Data%20Receiver.png">
</p>

# Connection with other services
The SDR service has 3 connection points:
* REST API Endpoint: This is a API endpoint availed by SDR to receive data from traffic pole sensors. (Note: This uri can also be tapped into using Postman for manually testing the service)
* Database connection : As already mentioned, SDR service is responsible for logging errors in the sensor data/kafka services into a database. As such, a database connection is necessary. Database is hosted in a PostgreSQL server.
* Kafka connection : SDR makes use of a Kafka producer in order to send data over to the Sensor Data Controller.

# Working Principle
At the core of the SDR service is a Kafka Producer. Whenever SDR receives data from a traffic sensor/API call, it will initially invoke a validation service. This service validates the data based on the status received from the sensor. If the status is contained in the acceptable sensor states ("Red", "Green", "Yellow") then the Kafka Producer is invoked. In case of invalid sates a error is logged in the error database with the following fields:
1. Sensor ID (_Primary Key_)
2. Sensor Location
3. Timestamp of when the error was logged (_Primary Key_)
4. Reason (Either _Invalid sensor state_ in case of invalid sensor state, or _Apache Kafka Error_ in cases when Kafka is unavailable)

For valid sensor data, the producer then tries to update the data into Apache Kafka. However, as mentioned above, if Kafka is unavailable then a proper error is logged.

# Layers
The SDR service is composed of 3 main layers:
1. REST Controller Layer
2. Kafka Producer Layer
3. DAO Layer

## REST Controller Layer
It consists of 3 HTTP request mappings:
* GET - /errorlog : This mapping is used to get all the errors logged currently in the error logging DB.
* GET - /errorlog/{id} : This mapping is used to get all the errors logged against a particular sensor.
* POST - /invoke-producer : This mapping is the implementation of the working principle of SDR. It invokes the method for Kafka producer which begins with the validation of the sensor data received as payload.

## Kafka Producer Layer
This layer makes use of a Kafka template to set the sensor data received, as a message under the topic "traffic-sensor-topic" if the sensor data is valid (otherwise the error is logged as being invalid in the DB). In timeout is reported while connecting to the Kafka topic or if Kafka services are themselves unreachable then a error is logged accordingly.

## Data Access Object Layer
This layer makes use of Spring JPA or Entity Manager in order to retrieve/remove/alter data in the error logging database.



