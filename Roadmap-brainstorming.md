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
    - [ ] Relation mapping to REST (model graph)
    - [ ] APIs to enable/disable REST endpoints
    - [ ] API explorer reflects endpoint changes (for example, adding new remote models after explorer is initialized)
    - [ ] Messaging based programming model (WebSocket, IoT)
    - [ ] Streaming support?
    
  * LDL & strong-model
    - [ ] Namespaces for model names (app defines a `User` model that extends loopback core `User`) - see [#397](https://github.com/strongloop/loopback/issues/397)
    - [ ] Model property metadata handling (validation, conversion, extension)
    - [ ] Query filter normalization/validation
    - [ ] Unify method metadata with property definitions
    - [ ] A way to describe aggregated models

  * ORM    
    - [ ] Polish CRUD method signatures
    - [ ] Options for referencial integrity handling 
    - [ ] Flexible hooks for Model and remoting lifecycle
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
    - [ ] Transaction for RDBMSs
    - [ ] Per-method hooks
    - [ ] Cascade deletions
    - [ ] Model inheritance and mixins
    - [ ] Performance in mapped DB operations, such as find multiple instances by ids from the through model.
    - [ ] Flexible validations
    - [ ] Declarative property constraints/conversion/formatting/defaults
    - [ ] More settings for id properties, uuid, autoIncrement
    - [ ] Composite id
    - [ ] Rough edges for relations (embedded, hasMany-through)
    - [ ] Make emitted events consistent 
    - [ ] Property defaults and database defaults
    - [ ] Promises
    - [ ] Messaging types of connectors
    - [ ] More connectors
    - [ ] Add more aggregation capabilities for the data graph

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
    - [ ] ACL for `include`

  * Performance

  * Express
    - [ ] Find out the common combination of middlewares and make them default to LoopBack apps
    - [ ] Improve existing express middlewares
    - [ ] Add missing middlewares such as metrics monitoring
    - [ ] Improve stream processing

  * Swagger 3.0 spec

My ambition for a LoopBack model will be:

1. A model has a list of managed properties and optional open properties
2. A model has a list of connections to other models or services
    - relations
    - scopes
    - custom methods
3. A model can have extra metadata for persistence/transfer/remoting
4. A model can have behaviors (methods) mixed in from connectors or custom code
5. The model properties and connections form a model graph
6. The model graph allows you to read/write local states (properties) and connected states (connections)
7. The model graph allows you to navigate following connections
8. The model graph has the ability to pick and choose what information to be selected
    - select a list of instances 
    - select a list of properties for a given instance
    - select a list of connected instances or data
    - embed the data or embed the links