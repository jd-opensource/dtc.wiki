## Overview
DTC is a high performance Distributed Table Cache system designed by JD.com that offering hotspot data cache for databases in order to reduce pressure of database and improve QPS.

![](https://camo.githubusercontent.com/092919a7a754910c42e4c5942bb52d27afe309f39ab5115f9750d1c9e010f04b/687474703a2f2f73746f726167652e333630627579696d672e636f6d2f62712d696e7374616c6c2f72656c656173652f6172636869746563747572652e706e67)

The DTC system consists of the following components:
* **Agent** - Provides key consistent hash routing in order to reduce connections and improve performance.
* **Dtcd** - Provides hot data caching service.
* **Connector** - Provides connection and communication between cache and persistent storage database such as MYSQL.

## Feature
* Database Protection
  - protection for null node, prevent cache breakdown.
  - provide long-term data caching, and prevent cache penetration.
  - data source thread available, protect the database with a limited number of connections.
  - Estimated timeout strategy to reduce invalid database requests.
* Data consistency
  - write-through strategy, ensure cache and database data consistent.
  - barrier strategy to prevent update requests lost while concurrcy.
* Performance
  - integrated memroy allocation strategy to avoid frequent system calls.
  - I/O multiplexing to handle concurrcy requests.
  - multiple data structure models to improve memory performance.
* Scalability
  - cache node expands horizontally to enhance cache capacity.
  - cache node expands vertically, supports slave reading, and solve the bottleneck of hot keys.
  - provide sharding, supports for persistent storage scalable.
## Performance
* DTC can process 90,000 QPS of query requests at single-core cpu & single dtc instance.
* DTC can provide above 3,000,000 QPS query capability with above 99.9% hit rate and less than 200 μs response time in actual distributed scenarios.
## How to Build
DTC provides docker images for quick start:
* Start server docker:<br/>
```shell
docker pull dtc8/server:latest
docker run -i -t --name dtc-server -p 127.0.0.1:20015:20015 dtc8/server:latest
```

For more compile information, see [Building](docs/building.md).<br/>
Trying a demo, visit [QuickStart](docs/quickstart.md).

## License
JD.com © Copyright 2022 [JD.com](https://ir.jd.com/), Inc.<br/>
[Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0). visit for more details [LICENSE](./LICENSE).