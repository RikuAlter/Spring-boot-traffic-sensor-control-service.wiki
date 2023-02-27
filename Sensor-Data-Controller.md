# Purpose
The Sensor Data Controller (referred to as SDC) is responsible for retrieving messages from the Kafka topic (traffic-sensor-topic) created in the Apache Kafka broker, via a Kafka Listener and updating the messages into the sensor database. It also provides endpoints to any visual UI layer so that they can request the real-time sensor data stored in the database. 

# Schematic Overview

<p align="center">
<img src="https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service/blob/main/wiki-artifacts/img/Spring%20Data%20Controller.png">
</p>


# Connection with other services
The SDC is at the heart of our distributed Traffic Control Service as it responsible for managing connections with both the Visual UI layer and the sensor database. The SDC has a total of 4 connection points with other services:
* REST API Connection to Visual UI: SDC exposes a few endpoints to be accessed by any Visual UI layer (or Postman) to view data pertaining to all/single sensor(s) that is stored in the sensor database. It also allows the update of data for any particular sensor.
* REST API Connection to Physical/Visual Sensor: SDC makes use of an API endpoint exposed by the physical/virtual sensor to update their data in real time.
* Kafka Connection: SDC uses a Kafka listener to receive sensor data from all sensor objects and updates them to the sensor database.
* Database Connection: SDC maintains the live state of the sensors in a sensor database hosted in a PostgreSQL server.

# Working Principle
SDC implements a Kafka listener which retrieves the live sensor data placed in a topic in Apache Kafka server by the Sensor Data Receiver service. The sensor data is retrieved from Kafka and de-serialized to form an entity of type "Sensor". This entity is based on the "Sensor" table available in the database. The attributes/columns of the sensor table are:
1. Id
2. Status
3. Direction
4. Location
Once the Kafka message is wrapped into the Sensor entity, SDC then moves this entity entry into the database. SDC exposes a few endpoints to the Visual UI layer. Using these endpoints one might choose to:
1. View all the live sensor details
2. View current details against a particular sensor
3. Update the state of a sensor

In case one might update the state of a sensor, SDC sends a payload over to the virtual/physical sensor's endpoint to perform immediate update of its state and then it updates the state accordingly in the sensor database.

# Layers
The SDC service is composed of 3 main layers:
1. REST Controller Layer
2. Kafka Consumer Layer
3. DAO Layer

## REST Controller Layer
It consists of 3 HTTP request mappings:
* GET - /sensors: This mapping is used to get details on all the sensors.
* GET - /sensors/{id} : This mapping is used to get the current details of one sensor.
* PATCH - /sensors : This mapping is used to update the data in a physical/virtual sensor and its respective entry in the sensor database.

## Kafka Consumer Layer
The Kafka Consumer Layer implements a Kafka Listener to fetch the live status of the sensors from the Apache Kafka server under the topic: "traffic-sensor-topic". It then updates the state of the respective sensor in the database.

## Data Access Object Layer
This layer makes use of Spring JPA or Entity Manager in order to retrieve/alter a sensor data present in the sensor database.
