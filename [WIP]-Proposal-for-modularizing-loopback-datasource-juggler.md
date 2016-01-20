The purpose of this proposal is to come up with a strategy to separate out
`loopback-datasource-juggler` (Juggler) into individual components. The expected
outcome of this document is to build a list of user-stories (tasks needed to
deliver this epic) with input from involved parties (internal and community) to
pragmatically refactor this project based on separation of concerns (SoC).

#### Developer experience

We begin by starting from the "developer experience" angle because for the next
iteration of Juggler to be successful, it must be "good enough" out-of-box and
provide extension points for end-users to build in their own capabilities when it isn't.

#### Lifecycle

This leads us to the high level overview of how Juggler is used in the overall
architecture of LoopBack (LB):

LoopBack ---> Juggler ---> Data Source

1. LB asks Juggler to fetch some data
  - LB has no knowledge of how Juggler will perform the task
  - LB has no knowledge of which data source will be used
  - LB must use the API provided by Juggler
- Juggler makes requests to various data sources on behalf of the client (in
  this case, LB)
  - Juggler maintains the list of data sources registered
    - Data sources are registered during boot and run times
  - 
