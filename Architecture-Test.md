# * Brief outline of milestones
The following milestones have the very main tasks and activities for implement the API:
1. Desing and Architecture of the Solution : Review of proposed architecture, technology used and
   review of solution design reusable for different providers of thermostats.
2. Development of the API: Design relational of database, coding the methods get/put of the API and log the events.
3. Technical tests of the API: documentation and test: scenario of set the mode (heating/cooling) and temperature.
4. Implementation of the API: configuration and installation of dockers and management task (monitoring).

Furthermore exists some neccesary activities for covering the project totally as documentation and stabilization if is needed. With the 2 developers full stack and me the first deliverable of project can be ready with 130 hours of work. 
# * Technologies used to achieve the goal
It is proposed to use a microservices architecture with "dockers", this makes that the solution be scalable and easily portable because could be implemented over one on-premise infraestructure or in the cloud. Microservices describes a particular way of designing software applications like sets of independent implementation services. It has evolved from the traditional service-oriented architecture (SOA) with flexible coupling of components to components and infrastructure of decoupled services. The microservices are based on business capabilities independently of the Implementation platform that are usually fully automated.

Among the components of the architecture are the followings:

API MANAGEMENT: NGNIX is used as API Management for load balancing between several instances of the API microservice and to provide security at the transport level with the HTTPS protocol with its respective digital certificate and support for TLS protocol.

MySQL DATABASE: relational database that has the information of suppliers, thermostats, users and user roles of the API.

PROVIDER INTEGRATOR MICROSERVICE: Microservice with the purpose of integrate and comunicate with different API providers of thermostats, in this case only with the partner of the api. This microservice can be implemented over Spring Boot, NodeJS-Server or JAX-RS with Apache Camel for the integration of services. Furthermore this microservice will comunicate with MySQL and leave traces with log4j.

MICROSERVICE API: Microservice with the purpose of exposing the API to set the mode and temperature of the thermostats and that can be implemented with Spring Boot, NodeJS-Server or JAX-RS with Apache Camel for the integration of services. This microservice will communicate with the MySQL and leave traces with log4j.

*DATABASE IN MEMORY: Redis could be used for information that needed persist for example: url of API or any permission within of the platform and thus avoid go to disk for get data.

# * Overall architecture of the system

It is worth emphasizing that JSON services will be used because of its light format and because there will also be a direct connection (in addition to wifi connection) to set the thermostats.

With this propose architecture for the solution we achieve the two basic goals: to set the mode and temperature of the thermostats throught the API designed and the microservice for integrating differents providers API in the future.

Below I show you the general diagram of the system architecture and leave the links of the files that contain the definition of the API designed:

[Service definition JSON](https://github.com/marcelleonlafebre/TestCode2/blob/master/marcelleonlafebre_ThermostatControlAPI_1.0.0_swagger.json)

[Service definition YAML](https://github.com/marcelleonlafebre/TestCode2/blob/master/marcelleonlafebre_ThermostatControlAPI_1.0.0_swagger.yaml)

![Solution Architecture Diagram](https://github.com/marcelleonlafebre/TestCode2/blob/master/Solution%20Architecture%20Diagram.JPG)

