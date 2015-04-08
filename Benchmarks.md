#### Issue

Various reports have been coming in regarding LoopBack memory leaks and performance issues. At this time, we do not have sufficient insight into areas that need attending to.

#### Purpose

To come up with a general strategy on how to implement benchmarking in all relevant LoopBack repositories.

#### Questions

- Which areas do we cover (CPU, memory, leaks, requests per second, etc)?
- Which repositories will we cover (remoting, juggler, connectors, etc)?
- Which repositories do we start with (connectors first, then juggler, then remoting, etc)?
- How do we organize coverage (module level benchmarks in repos, integration level benchmarks in loopback, etc)?
- What tooling will we use (Apache AB, node-memwatch, etc)?
- How will we automate (CI, regressions, etc)?
- How will we organize the items in the `benchmarks` directory? (by feature, regressions, etc)?

#### Strategy

We will create a `benchmarks` directory in each relevant LoopBack repository to store benchmark related tests/code.

##### [Software performance testing](http://en.wikipedia.org/wiki/Software_performance_testing)

- [Load testing](http://en.wikipedia.org/wiki/Load_testing)
- [Stress testing](http://en.wikipedia.org/wiki/Stress_testing)
- [Soak testing](http://en.wikipedia.org/wiki/Software_performance_testing#Soak_testing)

##### Tools

- [Apache AB](http://httpd.apache.org/docs/2.2/programs/ab.html) - Load testing
- [node-memwatch](https://github.com/lloyd/node-memwatch) - Leak detection/Soak testing

##### Actionable items

- [ ] Spike on a tool that operates like [`mocha`](http://mochajs.org/), but for benchmarking
- [ ] Create a `benchmarks` directory in each LoopBack related repo for module level benchmarks