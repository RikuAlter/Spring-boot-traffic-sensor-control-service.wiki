# Purpose
The Error Reporting Service (referred to as ERS from here on) is responsible to retrieve all the errors logged in the error database for a particular broker and then sends the data to the respective support team(Kafka maintenance team/Sensor maintenance team). ERS implements a Spring scheduler in order to send the emails to both support teams on a 2-minute basis.  

# Schematic Overview

<p align="center">
<img src="https://github.com/RikuAlter/Spring-boot-traffic-sensor-control-service/blob/main/wiki-artifacts/img/Error%20Reporting%20Service.png">
</p>

# Connection with other services
ERS has 3 notable connection points with other services:
1. SMTP connection: This connection is used to send the error data to a particular support team over GMAIL service.
2. Database connection: ERS has connection to the error database maintained by the Sensor Data Receiver layer.
3. REST API connection: ERS exposes a API endpoint to allow manual invocation of the mailing service. 

# Working Principle
ERS is mainly a mailing service which uses Java Mail Sender to establish a SMTP connection to Gmail services and send a mail requesting support action to the Kafka/sensor maintenance team. ERS executes the mail sender service for Kafka support and Sensor support at every 2 minute mark from application start. It also allows manual mail invocation to the support teams. When invoked, ERS fetches all records from the error logging table with the following attributes:
1. Sensor ID (_Primary Key_)
2. Sensor Location
3. Timestamp of when the error was logged (_Primary Key_)
4. Reason (Either _Invalid sensor state_ in case of invalid sensor state, or _Apache Kafka Error_ in cases when Kafka is unavailable)

It segregates the data based on the type of error (reason), ERS then compiles a Simple Mail Message with all the error details and forwards it to the respective support team. Once the mail is sent to support, ERS finally removes all the sent data as it would be redundant to maintain error logs for reported errors in the database.

# Layers
The ERS is composed of 3 main layers:
1. REST Controller Layer
2. DAO Layer
3. Mailing Service Layer

## REST Controller Layer
It consists of 1 HTTP request mapping:
* POST - /invokeEmailSender/{broker} : This mapping is used to invoke the mailing service manually for a given broker type.

## Data Access Object Layer
This layer allows ERS to fetch all the error log entries and remove the entries that are already reported to the support team.

## Mailing Service Layer
ERS makes use of Java Mail Sender to send mail containing the error log entries using Gmail SMTP service settings to per-configured support team mail addresses.
