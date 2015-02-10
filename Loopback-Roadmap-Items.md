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
    - [ ] Consistent HTTP mapping following common REST practice/style (2)
    - [ ] Flexibility to support more REST API styles such JSON APIs (6)
    - [ ] Hierarchical resolution and mapping of HTTP request to Node.js methods (Internal, 2)
    - [ ] API explorer reflects endpoint changes (for example, adding new remote models after explorer is initialized) (1, to verify if it's still an issue)
    - [ ] Messaging based programming model such as WebSocket, IoT, maybe strong-messaging (9)
    - [ ] Better Streaming support? (4)
    - [ ] Swagger 2.0 and RAML specs (2)
    - [ ] Allow 3rd parties to provide a npm module implementing a custom transport/adapter 
    
  * LDL & strong-model
    - [ ] Model property metadata handling (validation, conversion, extension, defaults) (5)
    - [ ] More settings for id properties, uuid, autoIncrement (6)
    - [ ] Externalize method metadata (5)
    - [ ] First-class construct to build/describe aggregated models to support client's view (7)
    - [ ] Ability to define new property types (internal, 3)
    - [ ] Better way to handle inheritance and mixins (including how to extend built-in models) (8)
    - [ ] app-scoped registry for models, make it possible to use the `same` models for different data sources (8)
    - [ ] Refactor modeling capability into a separate module (such as strong-model) (6)

  * ORM    
    - [ ] Polish CRUD method signatures (WIP) (8)
    - [ ] Optional options argument for all datasource/connector injected methods (7)
    - [ ] Options for referencial integrity handling (5) 
    - [ ] Flexible hooks for Model and remoting lifecycle (WIP) (9)
    - [ ] Relation optimization (8)
    - [ ] Index/relation handling in automigrate/autoupdate (5)
    - [ ] Refactor SQL based connectors to extract common code into the base SQL connector (8)
    - [ ] Composite id (primary key) support (#126) (4)
    - [ ] Lazy connection for datasources/connectors (4)
    - [ ] Ability to observe model instances (3)
    - [ ] Promise style of CRUD methods (7)
    - [ ] KV connectors (5)
    - [ ] Cursor/event based data fetching (generator?) (6)
    - [ ] RDBMS transaction (7)
    - [ ] Join/GroupBy/... (6)
    - [ ] Add executeNative() to DataSource (throw if the connector doesn't support) (5)
    - [ ] Support more flags for model properties, such as persistent and serializable (7)
    - [ ] RegExp operator for queries (8)
    - [ ] Performance in mapped DB operations, such as find multiple instances by ids from the through model. (8)
    - [ ] Flexible/more granular validations (5)
    - [ ] Rough edges for relations (embedded, hasMany-through) (more tutorials) (8)
    - [ ] Make emitted events consistent (6)
    - [ ] Add more composition/aggregation capabilities for the data graph (?)
    - [ ] Add aggregate API (avg, sum, max, min, group, having, distinct) (6)
    - [ ] Multitenant and/or sharding (7)

  * Architecture
    - [ ] Pluggable authentication providers decoupled from the user model (8)
    - [ ] Component/plugin architecture (7)
    - [ ] Dependency injection (5)
    - [ ] Improve configuration management with templating (6)
    - [ ] First-class microservices with LoopBack (6)

  * Security
    - [ ] Enforce ACLs at each model level for aggregated model operations, including inclusion and navigation of related models (8)
    - [ ] Post-operation ACL checks (7)
    - [ ] Best practice security guide with LoopBack (7)
    - [ ] More fine-grained ACL hooks (6)

  * Express
    - [ ] Middleware ordering
    - [ ] Co-routine style middleware
    - [ ] Code generators to provision opinionated frameworks

  * ES6/7 features and other ideas from TypeScript/AtScript/6to5
    - [ ] ES6 Promises
    - [ ] ES6 generators
    - [ ] ES7 async/await
    - [ ] AtScript annotations
    
