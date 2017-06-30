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

### Reference Architecture - Principles

* All data and functionality should be exposed through service-oriented APIs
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
* Public APIs shall be documented

### Reference Architecture - Practices

* Services should strive to be small and do one thing well
* Services should be loosely coupled and have bounded contexts
* Service APIs should be RESTful and stateless (review - add SOAP?, legacy migration?)
* API response codes must be correct and meaningful
* Strive toward one data standard and set of resource definitions for each type of data
* Support no more than two
* Smart endpoints and dumb pipes
* Open source with permissible license (e.g. Apache 2.0)

### Layers

### Potential Open Source Components

* Communication / Messaging
    * Apache Kafka, RabbitMQ
* Registration / Discovery
    * Consul, Hyperbahn, ZooKeeper
* Load Balancing
    * AWS Elastic Load Balancer, Netflix Eureka, HAProxy, Nginx
* Security
    * Heart Working Group, Argonauts, OAuth2, OpenID Connect, User Managed Access (UMA, Kantara), SAML