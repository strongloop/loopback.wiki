This issue tracks design/implementation gaps in LoopBack.

1. Categories
  * Impacts
    - Functional enhancements (FE)
    - Breaking API changes (API) 
    - New programming models (PM)
    - Internal refactoring (IR)
  * Efforts

2. High level issues

  * strong-remoting
    - [ ] Consistent HTTP mapping following common REST practice/style
    - [ ] Hierarchical resolution and mapping of HTTP request to Node.js methods
    - [ ] API explorer reflects endpoint changes (for example, adding new remote models after explorer is initialized)
    - [ ] Messaging based programming model (WebSocket, IoT)
    - [ ] Better Streaming support?
    - [ ] Swagger 2.0 and RAML specs
    
  * LDL & strong-model
    - [ ] Namespaces for model names (app defines a `User` model that extends loopback core `User`) - see [#397](https://github.com/strongloop/loopback/issues/397)
    - [ ] Model property metadata handling (validation, conversion, extension, defaults)
    - [ ] More settings for id properties, uuid, autoIncrement
    - [ ] Unify method metadata with property definitions
    - [ ] A way to describe aggregated models
    - [ ] Ability to define new types
    - [ ] Better way to handle inheritance and mixins (including how to extend built-in models)

  * ORM    
    - [ ] Polish CRUD method signatures (WIP)
    - [ ] Options for referencial integrity handling 
    - [ ] Flexible hooks for Model and remoting lifecycle (WIP)
    - [ ] Relation optimization
    - [ ] Index/relation handling in automigrate/autoupdate
    - [ ] Refactor SQL based connectors to extract common code into the base SQL connector
    - [ ] Composite id (primary key) support (#126)
    - [ ] Lazy connection for datasources/connectors
    - [ ] Reactive handling of model changes (addition & removal)
    - [ ] Promise style of CRUD methods
    - [ ] KV connectors
    - [ ] Cursor/event based data fetching
    - [ ] RDBMS transaction
    - [ ] Join/GroupBy/...
    - [ ] Add executeNative() to DataSource
    - [ ] Support more flags for model properties, such as persistent and serializable
    - [ ] Regexp match
    - [ ] Performance in mapped DB operations, such as find multiple instances by ids from the through model.
    - [ ] Flexible validations
    - [ ] Rough edges for relations (embedded, hasMany-through)
    - [ ] Make emitted events consistent
    - [ ] Add more composition/aggregation capabilities for the data graph
    - [ ] Multitenant and/or sharding

  * Architecture
    - [ ] Pluggable authentication providers decoupled from the user model
    - [ ] Component/plugin architecture
    - [ ] Configuration management
    - [ ] Dependency injection
    - [ ] Microservices with LB

  * API gateway
    - [ ] oAuth 2.0
    - [ ] proxy
    - [ ] mediations

  * Security
    - [ ] Enforce ACLs at each model level for aggregated model operations, including inclusion and navigation of related models
    - [ ] Best practice security guide with LoopBack

  * Performance

  * Express
    - [ ] Middleware ordering

  * ES6/7 features and other ideas from TypeScript/AtScript/6to5
    - [ ] ES6 Promises
    - [ ] ES6 generators
    - [ ] ES7 async/await
    - [ ] AtScript annotations
    
