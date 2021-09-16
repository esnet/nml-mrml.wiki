![Modeling Overview](https://github.com/esnet/nml-mrml/blob/master/drawing/SENSE-Data-Collection-Modeling-v1.png)

### RMs Advertise Data Collection Capabilities

1. RM is responsible for adding `mrs:DataCollectionService` attached to a Topology or switch/host Node as needed. 
   * The service uses `nml:NetworkAddress` to expose the data collector hosting server IP and port information.
   * `nml:NetworkCapabilty` indicates types of collectors and associated capabilities, such as allowed range of data scraping intervals. 
   * The service will include the ports available for data collection through `nml:hasBidirectioanlPort`.

2. RM is also responsible for add additional data plane attributes such as SNML ifName and ifIndex for switch ports, and VLAN for host NICs, etc. These are modeled as `nml:NetworkAddress`

