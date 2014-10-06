# LoopBack policy framework
## Introduction

LoopBack is a Node.js framework for building API servers. With LoopBack, you encapsulate your business data and logic as models (including properties and methods). Models can be attached to data sources which in turn use connectors to interact with databases and other backend services. The data source attachments empowers a model with most common data access or service wrapping capabilities, such as CRUD or calling existing REST or SOAP apis. Models represent the API logic and they can be exposed to various transports/protocols to provide remote access, including REST endpoints.

In the exercises of leveraging LoopBack to build APIs, a lot of you may have realized the need to address some of the cross-cutting concerns beyond the typical functional efforts. To make it concrete, you probably have questions around how to achieve the following:        
 
- To authenticate users and client applications using oAuth 2.0
- To collect metrics information for API calls
- To enforce rate limiting for REST api endpoints
- To perform json/xml conversions for requests/responses
- To control access to certain model methods (ACL)
- To log/audit database access

We realize that most of the logic above is orthogonal to the typical business logic that provides services or data as APIs. How do we implement such behaviors? The answers you are given so far are:

- Add an express middleware
- Set up remoting hooks
- Use declarative ACLs
- Configure model hooks

These solutions work to some extent. But there are shortcomings, such as:

- The APIs are different
- The code is ad-hoc and cannot be reused
- There is no management/configuration capabilities, for example, developers have to manually control the order of express middlewares.

In addition to the use cases we mentioned above, we are also building an API gateway. The API gateway will be a loopback application that runs mostly logic to handle HTTP requests, such as authentication, metrics, rate limiting, logging, and proxying. Once the request is allowed to proceed, the gateway will dispatch/forward it to corresponding backend servers, including LoopBack api servers or other systems that expose APIs.

It would be desirable to have a unified way to define, implement and manage the cross-cutting functions. That will be the LoopBack policy framework. We’ll introduce policies as first-class programming constructs in addition to models. You can think of policies as the aspect oriented programming for LoopBack.    

Before we further explore the details, let’s visit a typical LoopBack request processing flow to better understand what’s happening behind an API request.

## LoopBack Pipelines

At runtime, each LoopBack application will have a few layers that handle incoming requests. Depending on where the request is originated, it may start at different layers. For example, a REST api call will hit the transport layer first while a server side Node.js api call will begin its trip directly from the model. The following diagram illustrates the layers that are responsible for fulfilling or processing api requests.  

[[/images/loopback-pipeline.png]]

There are typically four layers involved:

- Transport: Listen on incoming messages and unmarshal them into request objects. For example, LoopBack uses express to accept HTTP requests and produce HTTP responses.
- Remoting: Resolve the request objects to Node.js objects as receivers and methods to be invoked.
- Model: Delegate data access requests to connector implementations
- Connector: Dispatch CRUD and other model methods to database driver calls to the backend system.

Let’s walk through a REST call such as ‘GET /api/orders’ to see how it flows. 

1. The browser sends a GET http://localhost:3000/api/orders request to the loopback application that hosts the order model.
2. The express layer receives the http request. It constructs ‘req’ and ‘res’ objects and pass them through a list of registered middleware that match the route (/api/orders). Some of the middleware will add more contextual information to the req object. The request might be rejected by a middleware, for example, the token authentication or rate limiting middleware. 
3. As the loopback REST middleware (registered by strong-remoting) takes control, it resolves the request to Order.find().
4. Before the Order.find() method is invoked, there might be beforeRemote hooks. One of them is the ACL check, which will check if the request can be allowed based on ACL rules matching the model method.
5. There might be local hooks around the model methods too. This is necessary as not all requests are from remote clients. Such hooks will be triggered. 
6. Finally Order.find() is invoked. It will delegate the connector query for all order instances from the underlying database.
7. The connector translates the query into a native one, for example, mysql connector will construct a SQL SELECT * from ORDER statement and execute it through the driver.
8. Once the response is produced from the callback function, it will be bubble up to the callback chain. Along the way over each layer, there could be response hooks triggered too.
9. Finally an HTTP response is sent back to the browser with an array of orders in JSON format.

The whole trip of an API in LoopBack (maybe span multiple LoopBack instances) is to pass context (including the request itself and other related information) through the layers. Within each layer, there are one or more handlers that consumes data from the context, produces more data into the context, and make decisions to proceed or fail. These pipelines will be the plumbing infrastructure to enforce policies at runtime.

## Loopback Policies

A loopback policy is a unit of logic that enforces certain rules against requests. It is orthogonal to a model that provides the business data and function. For example, a policy can:
 
- Enforce rate limiting
- Implement the retry
- Validate data
- Collect metrics
- Check ACLs

Policies are aspects that are:
- Configurable
- Manageable
- Composable

Simple composition vs Advanced composition
- simple composition: dependency and phase based
- advanced composition: rule based

## Policy definition

A policy can be defined in /policies/<policy-name>.json

## Policy implementation

Each policy should implement the following method:

```js
function(ctx, next) {
...
}
```
 
## Policy configuration

Analogy to rule engine terms

| Policy      | Rule Engine (such as nools) |
|-------------|-----------------------------|
| Criteria - decides when the policy should be enforced | Rule - A collection of constraints that must be satisfied for in order for an action to occur. |
| Logic - the code to be executed when the criteria has been met | action - The code that will execute when a all of a rule's constraints have been satisfied. |
| Context - an object that the policy is being evaluated against to consume/produce data | fact - An object/item inserted into a session that the rule's constraints match against. |
| Layer - The container of the invocation chain | flow - This is container for rules that will be executed, you can think of it as a rule book.|
| Request - The invocation stack of a given request by the loopback runtime | session - This is an "instance" of a flow used to match facts. Sessions are obtained from a flow.|


## Bootstrap policies

The loopback-boot module should be extended to load policies, define execution plans and inject handlers into pipelines for various layers.