## Reference Architecture Working Group Meeting Minutes 5/19/2017

### Agenda

* Reference Architecture
    * Goals
    * Principles
    * Practices
    * Layers
* Potential Open Source Components

### Reference Architecture - Goals

* Enable fine-grain modularity
* Promote reusability
* Promote interoperability
* Promote innovation
* Support migration path
* Establish trust framework for nationwide information exchange 
    * _possible?_
         * _Something we should strive for_

### Reference Architecture - Principles

* _All data and functionality should be exposed through APIs_
    * _Replace APIs with "service-oriented APIs"_
* Standardize service boundaries (e.g. APIs), not internals
    * Focus on data standards and resource definitions
* All service APIs must be designed to be able to expose the interface to the outside world
    * Even if that is not the immediate intent
* Hide internal implementation details through APIs
* Keep APIs technology agnostic
    * It doesn’t matter what technology is used in the service
* Make services simple for consumers 
    * Easier to use and replace
* Must be transparent and reusable
* Must use open standards
* _(new) Public APIs shall be documented_

### Reference Architecture - Practices

* Services should strive to be small and do one thing well
* Services should be loosely coupled and have bounded contexts
* _Service APIs should be RESTful and stateless_
     * _Needs further review - add SOAP?, legacy migration?_
* API response codes must be correct and meaningful
* _Strive toward one data standard and set of resource definitions for each type of data_
     * _Support no more than two_
     * _More thought needed on this - will address again next week_
* Smart endpoints and dumb pipes
* Open source with permissible license (e.g. Apache 2.0)

### Layers

[[https://github.com/MITA-Governance-Board/Reference-Architecture/blob/master/images/layers-20170519.png]]

### Potential Open Source Components

* Communication / Messaging
    * Apache Kafka, RabbitMQ
* Registration / Discovery
    * Consul, Hyperbahn, ZooKeeper
* Load Balancing
    * AWS Elastic Load Balancer, Netflix Eureka, HAProxy, Nginx
* Security
    * Heart Working Group, Argonauts, OAuth2, OpenID Connect, User Managed Access (UMA, Kantara), SAML