## Reference Architecture Working Group Meeting Minutes 5/26/2017

### Agenda

* CNSI transactional use cases
* Review Goals, Principles, Practices
* Layers and open source components
* Working group expectations
* Define tasks (owners)

### Review Goals

Members agreed on goals discussed last week - no changes.

### Review Principles

Members agreed on principles discussed last week - no changes.

### Review Practices

* Changes
    * _Strive toward one data standard and set of resource definitions for each type of data_
         * _Leveraging ONC Interoperability Standards Advisory_
         * _Support no more than two_
         * _ACTION: Add examples for data formats_

### Layers

[[https://github.com/MITA-Governance-Board/Reference-Architecture/blob/master/images/layers-20170526.png]]

### Open Source Components (Owners to Review Technology)

* Platform as a Service (MITRE)
    * Red Hat OpenShift (Docker, Kubernetes)
* Communication / Messaging (CNSI)
    * Apache Kafka, RabbitMQ
* Registration / Discovery
    * Consul, Hyperbahn, ZooKeeper
* Load Balancing
    * AWS Elastic Load Balancer, Netflix Eureka, HAProxy, Nginx
* Security (MITRE, CNSI – SAML, experience with states)
    * Heart Working Group, Argonauts, OAuth2, OpenID Connect, User Managed Access (UMA, Kantara), SAML
