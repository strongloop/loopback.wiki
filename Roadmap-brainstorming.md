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
    
  * LDL
    - [ ] Model property metadata handling (validation, conversion, extension)
    - [ ] Query filter normalization/validation
    - [ ] Unify method metadata with property definitions
    - [ ] A way to describe aggregated models

  * ORM    
    - [ ] Polish CRUD method signatures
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

  * Architecture
    - [ ] Pluggable authentication providers decoupled from the user model
    - [ ] Component/plugin architecture
    - [ ] Configuration management
    - [ ] Dependency injection
    - [ ] Microservices with LB
