![Modeling Overview](https://github.com/esnet/nml-mrml/blob/master/drawing/SENSE-Data-Collection-Modeling-v1.png)

### SENSE-RMs Advertise Data Collection Capabilities

1. RM is responsible for adding `mrs:DataCollectionService` attached to a Topology or switch/host Node as needed. 
   * The service uses `nml:NetworkAddress` to expose the data collector hosting server IP and port information.
   * `nml:NetworkCapabilty` indicates types of collectors and associated capabilities, such as allowed range of data scraping intervals. 
   * The service will include the ports available for data collection through `nml:hasBidirectioanlPort`.

2. RM is also responsible for add additional data plane attributes such as SNML ifName and ifIndex for switch ports, and VLAN for host NICs, etc. These are modeled as `nml:NetworkAddress`

### SENSE-O constructs delta to instrument instantiation and operation of `mrs:DataCollector` and associated `mrs:NetworkMeasurement` sessions. 
   * `mrs:providesDataCollector` in delta represents instantiation of a new data collector with a specified duration `nml:lifetime`. It also has db_ipv4_address, db_port etc. (of `mrs:NetworkAddress` type) to specify where the collected data is sent to. Additional collector specific configuration is derived based on the capabilities advertised from `mrs:DataCollectionService`.
   * A data collector use `nml:hasBidirectionalPort` to include the interface / sub-interface for the traffic flow targeted by its collection sessions. 
   * A data collector can include one or more `mrs:NetworkMeasurement` to model active collection sessions. Each has specific `nml:lifetime`, target switch / server address (ipv4 and port etc. as derived from the applicable hosting Node / Topology NetworkAddress values).
   * `mrs:NetworkAttribute` define additional parameters for a `mrs:NetworkMeasurement` session, such as distinguished collection job name and tags.
