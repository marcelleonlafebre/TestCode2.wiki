# * Brief outline of milestones
The following milestones have the very main tasks and activities for implement the API:
1. Desing of and Solution and Architecture 
   Review of proposed architecture and technology used
   Review of solution design reusable for different providers of thermostats
2. Development of the API
   Design Relational of Database
   Code the methods get/put of the API
   Log the events
3. Technical tests of the API
   Documentation and test: Scenario of set the mode (heating/cooling) and temperature
4. Implementation of the API
   Configuration and installation of dockers and management task (monitoring)
Furthermore exists some neccesary activities for covering the project totally as documentation and stabilization if is needed. With the 2 developers full stack and me the first deliverable of project can be ready with 130 hours of work. 
# * Technologies used to achieve the goal
It is proposed to use a microservice architecture with dockers. Microservices describes a particular way of designing software applications like sets of independent implementation services. It has evolved from the traditional service-oriented architecture (SOA) with flexible coupling of components to components and infrastructure of decoupled services. The microservices are based on business capabilities independently of the Implementation platform that are usually fully automated.
Among the components of the architecture are the followings:
API MANAGEMENT: NGNIX is used as API Management for load balancing between several instances of the API microservice and to provide security at the transport level with the HTTPS protocol with its respective digital certificate and support for TLS protocol.


# * Overall architecture of the system
![Solution Architecture Diagram](https://github.com/marcelleonlafebre/TestCode2/blob/master/Solution%20Architecture%20Diagram.JPG)Welcome to the TestCode2 wiki!
