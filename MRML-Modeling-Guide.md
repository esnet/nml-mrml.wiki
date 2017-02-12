## Table of Contents
* Semantic Model Schema
    * [Network Markup Language (NML)] (#network-markup-language)
    * [Multi-Resource Markup Language (MRML)] (#multi-resource-markup-language)
* Modeling Requirements for Network Providers
    * [Provider Network Topology] (#provider-network-topology)
        * [Requirements] (#requirements)
        * [Examples] (#examples)
    * [Inter-Domain Connectivity] (#inter-domain-connectivity)
        * [Requirements] (#requirements-1)
        * [Examples] (#examples-1)
    * [Network Virtual Functions] (#network-virtual-functions)
        * [Requirements] (#requirements-2)
        * [Examples] (#examples-2)
* Modeling Requirements for End Sites
    * [Site Network Topology] (#site-network-topology)
        * [Requirements] (#requirements-3)
        * [Examples] (#examples-3)
    * [Compute and Storage Servers] (#compute-and-storage-servers)
        * [Requirements] (#requirements-4)
        * [Examples] (#examples-4)
    * [Site Clouds] (#site-clouds)
        * [Requirements] (#requirements-5)
        * [Examples] (#examples-5)

***

#### Network Markup Language

Adopting the NML structure, we describe network topology by using three categories of elements: Resource, Service and Relationship. NML Resources include Topology, Node, Port, BidirectionalPort, Link, BidirectionalLink, Label, LabelGroup etc. These NetworkObjects have hierarchies on their owns. Topology could contain another layer of Topologies. Node can contain other Nodes. BidirectionalPort can contain sub-level BidirectionalPort. Such recursive hierarchies form the basis for defining physical and technology layers as well as virtualizations and overlays.

We extend the NML Base Schema by enhancing the BidirectionalPort with ubiquitous relationships from other NetworkObjects and hierarchical use. We recommend using BidirectionalPort and BidirectionalLink when possible to reduce the complexity of unidirectional Port and PortGroup.

* [OGF NML Base Schema Document] (https://www.ogf.org/documents/GFD.206.pdf)
* [NML Base Schema OWL] (https://github.com/MAX-UMD/NML-MRML/blob/master/schema/rdf-owl/nml-base.owl)
* [NML Base Schema Extension OWL] (https://github.com/MAX-UMD/NML-MRML/blob/master/schema/rdf-owl/nml-base-ext.owl)
    * Adds **_nml:hasBidirectionalPort_** property from **_nml:NetworkObject_** and subclasses to **_nml:BidirectionalPort_**.
    * Adds **_nml:belongsTo_** property as inversion of **_nml:hasTopology_**, **_nml:hasNode_**, **_nml:hasDirectionalPort_** etc. properties.
    * Adds **_nml:serviceProvidedBy_** property as inversion of **_nml:hasService_** property.

#### Multi-Resource Markup Language

MRML reuses NML Resources **_nml:Topology_**, **_nml:Node_**, **_nml:Port_** **_nml:BidirectionalPort_** etc. as _Containers_. In other words, these make the _Nested Boxes_ or _Nested Pipes_ to define physical and virtual topologies. Some new Resources, such as Volume, Bucket, RoutingTable, Route, FlowTable, Flow etc., are also added in MRML.

MRML absorbs a few NML Services such as **_nml:SwitchingService_** and **_nml:AdaptationService_** and defines much rich set of Services, including **_mrs:HypervisorService_**, **_mrs:StorageService_**, **_mrs:BlockStorageService_**, **_mrs:ObjectStorageService_**, **_mrs:RoutingService_**, **_mrs:OpenflowService_**, **_mrs:DataTransferService_** etc. These Services are associated with the Resources to carry dynamic states, characteristics and statistics. Operations are applied to the services including changing states, adding and removing virtual resources and overlay services. 

* [MRML Schema OWL] (https://github.com/MAX-UMD/NML-MRML/blob/master/schema/rdf-owl/nml-mrs-ext-v2.owl) 

#### Provider Network Topology

##### Requirements
1. Provider defines each network domain as an **_nml:Topology_** instance with a unique resource URI. 
2. A minimal domain model should consist of a number of border **_nml:BidirectionalPort_** instances under the **_nml:Topology_** instance. There should be at least one **_nml:SwitchingService_** instance that includes these **_nml:BidirectionalPort_** instances through the **_nml:hasBidirectionalPort_** property.
3. It is optional for the provider to define a **_nml:Node_** level between **_nml:Topology_** and  **_nml:hasBidirectionalPort_**, where **_nml:SwitchingService_** will belong to the **_nml:Node_**. **_nml:isAlias_** property should be used to interconnect internal (**_nml:Node_** -> **_nml:hasBidirectionalPort_**) instances. There could also be mixed ( **_nml:Topology_** -> **_nml:Node_** -> **_nml:BidirectionalPort_** ) and ( **_nml:Topology_** -> **_nml:BidirectionalPort_** ) definitions.
4. By default, the **_nml:SwitchingService_** should use Ethernet / VLAN encoding / labeling. The labelSwapping capability will depends on the actual support by providers hardware. We shall provide separate guide for  other layers **_nml:SwitchingService_** modeling, such as that for optical layer, in future.
5. Instantiation of layer-2, say VLAN, cross-connect between **_nml:hasBidirectionalPort_** instances under a **_nml:SwitchingService_** is defined as **_mrs:SwitchingSubnet_**. The relationship from **_nml:SwitchingService_** to **_mrs:SwitchingSubnet_** is through the **_mrs:providesSubnet_** property. 
5. If modeling layer-3 or openflow services is required, the provider should define them based on the (**_mrs:RoutingService_** -> **_mrs:RoutingTable_** -> **_mrs:Route_**) hierarchy or the (**_mrs:OpenflowService_** -> **_mrs:FlowTable_** -> **_mrs:Flow_** -> **_mrs:FlowRule_**) hierarchy. 

##### Examples
* [ESNet + I2 Reduced Topologies](https://github.com/MAX-UMD/SENSE-Orchestrator/files/357883/esnet-i2-reduced.ttl.txt)
* Below is an excerpt from model of [MAX OpenStack Cloud](https://github.com/MAX-UMD/SENSE-Orchestrator/files/357962/max-rvtk-openstack.ttl.txt) virtual networks (Site Clouds section). This illustrates the usage of (**_mrs:RoutingService_** -> **_mrs:RoutingTable_** -> **_mrs:Route_**) hierarchy.
```
<urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest>
        a               nml:Topology ;
        nml:hasService  <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:routingservice> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:switchingservice> .

<urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:routingservice>
        a                         mrs:RoutingService ;
        mrs:providesRoute         <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest-subnet0:route-local> ;
        mrs:providesRoutingTable  <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:routingtable-main> .


<urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:routingtable-main>
        a             mrs:RoutingTable ;
        mrs:hasRoute  <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest-subnet0:route-local> .

<urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest-subnet0:route-local>
        a              mrs:Route ;
        mrs:nextHop    "local" ;
        mrs:routeFrom  <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest-subnet0> ;
        mrs:routeTo    <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest-subnet0:cidr> .

<urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest-subnet0:cidr>
        a          mrs:NetworkAddress ;
        mrs:type   "ipv4-prefix" ;
        mrs:value  "10.0.0.0/24" .
```
* Below is an excerpt from model of an OpenFlow network. This illustrates the usage of (**_mrs:OpenflowService_** -> **_mrs:FlowTable_** -> **_mrs:Flow_** -> **_mrs:FlowRule_**) hierarchy.
```
<urn:ogf:network:odl.maxgigapop.net:network>
        a            nml:Topology ;
        nml:hasNode  <urn:ogf:network:odl.maxgigapop.net:network:openflow:1> .

<urn:ogf:network:odl.maxgigapop.net:network:openflow:1>
        a                         nml:Node ;
        nml:hasService            <urn:ogf:network:odl.maxgigapop.net:network:openflow:1:openflow-service> .
 
<urn:ogf:network:odl.maxgigapop.net:network:openflow:1:openflow-service>
        a                         mrs:OpenflowService ;
        mrs:providesFlowTable     <urn:ogf:network:odl.maxgigapop.net:network:openflow:1:openflow-service:flow-table-0> .

<urn:ogf:network:odl.maxgigapop.net:network:openflow:1:openflow-service:flow-table-0>
        a                 mrs:FlowTable ;
        mrs:providesFlowTable  <urn:ogf:network:odl.maxgigapop.net:network:openflow:1:openflow-service:flow-table-0:flow-#UF$TABLE*0-1> .

<urn:ogf:network:odl.maxgigapop.net:network:openflow:1:openflow-service:flow-table-0:flow-#UF$TABLE*0-1:rule-match-1>
        a          mrs:FlowRule ;
        mrs:type   "ETH_TYPE" ;
        mrs:value  "35020" .

<urn:ogf:network:odl.maxgigapop.net:network:openflow:1:openflow-service:flow-table-0:flow-#UF$TABLE*0-1>
        a              mrs:Flow ;
        mrs:flowMatch  <urn:ogf:network:odl.maxgigapop.net:network:openflow:1:openflow-service:flow-table-0:flow-#UF$TABLE*0-1:rule-match-1> .
```

#### Inter-Domain Connectivity

##### Requirements
1. With both ( **_nml:Topology_** -> **_nml:Node_** -> **_nml:BidirectionalPort_** ) and ( **_nml:Topology_** -> **_nml:BidirectionalPort_** ) definitions, a border  **_nml:BidirectionalPort_** instance should use **_nml:isAlias_** property to connect with the peering border  **_nml:BidirectionalPort_** instance from the other domain. 
2. Peering **_nml:BidirectionalPort_** instances should have **_nml:LabelGroup_** with matching label ranges. We use **_nml:LabelGroup_** range to represent available labels and use individual **_nml:Label_** instances to represent labels that have been allocated under **_nml:BidirectionalPort_**.
3. Layer-3 inter-domain peering will be based on  **_mrs:RoutingSerivce_** (with **_mrs:type_** property value = _ebgp_) that belongs to border **_nml:Node_** instances. Details of (**_mrs:RoutingService_** -> **_mrs:RoutingTable_** -> **_mrs:Route_**) hierarchy are TBD.

##### Examples
* Refer to peering isAlias statements between the above [I2 AL2S](https://github.com/MAX-UMD/SENSE-Orchestrator/files/357883/esnet-i2-reduced.ttl.txt) (Provider Network Topology section) and the below [MAX DRAGON] (https://github.com/MAX-UMD/SENSE-Orchestrator/files/357854/max-dragon-model.ttl.txt) (Site Network Topology section).
* There is also fake inter-domain connectivity between ESnet and I2 AL2S defined in the above [ESNet + I2 Reduced Topologies](https://github.com/MAX-UMD/SENSE-Orchestrator/files/357883/esnet-i2-reduced.ttl.txt).

#### Network Virtual Functions

##### Requirements
1. Some network providers may want to model the Network Virtual Functions (NVF). An NVF is provided through generic compute hardware and software, or through provider's cloud. Refer to Site [Compute and Storage Servers] (#compute-and-storage-servers) and [Site Clouds] (#site-clouds) if the provider wants to model the Compute and Storage resources that host the NVFs. 
2. Alternatively, the provider may only model the Virtual Machines (VM) as **_nml:Node_** instances under **_nml:Topology_** and place the NVFs such as Open vSwitch (OVS) or Quagga BGP as specific Services associated with the VM nodes.
3. Finally, the NVFs can be defined directly under **_nml:Topology_** or a network device **_nml:Node_** for ultimate simplicity. 

##### Examples
* Below is an excerpt for modeling an OpenStack VM that has BGP virtual function enabled. The VM serves as a virtual router (BGP speaker for local VM cluster) to peer with Amazon AWS DirectConnect service.
```
<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1>
    a                         nml:Node ;
    mrs:type    "keypairName+icecube_key", "secgroupName+rains" ;
    nml:hasService <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga>;
    nml:hasBidirectionalPort   <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:eth0> .


<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga>
    a                        mrs:RoutingService ;
    mrs:providesRoutingTable <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp>.

<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp>
    a                        mrs:RoutingTable ;
    mrs:type                 "quagga-bgp" ;
    mrs:hasNetworkAddress    <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:router_id>,
                             <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:asn>;
    mrs:hasRoute <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws>.

<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:router_id>
    a                        mrs:NetworkAddress;
    mrs:type                 "ipv4";
    mrs:value                "10.10.0.1".

<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:asn>
    a                        mrs:NetworkAddress;
    mrs:type                 "bgp-asn";
    mrs:value                "65000".

<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws>
    a                        mrs:Route ;
    mrs:hasNetworkAddress    <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws:local_ip>,
                             <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws:asn> ;
    mrs:nextHop              <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws:remote_ip> ;
    mrs:routeFrom                 <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws:cluser_prefix_list> .

<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws:local_ip>
    a                        mrs:NetworkAddress;
    mrs:type                 "ipv4-local";
    mrs:value                "10.10.0.1".

<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws:remote_ip>
    a                        mrs:NetworkAddress;
    mrs:type                 "ipv4-remote";
    mrs:value                "10.10.0.2".

<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws:asn>
    a                        mrs:NetworkAddress;
    mrs:type                 "bgp-asn";
    mrs:value                "7224".

<urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract:vm1:routing+quagga:table+bgp:neighbor+aws:cluser_prefix_list>
    a                        mrs:NetworkAddress;
    mrs:type                 "ipv4-prefix-list";
    mrs:value                "10.196.180.0/16".
```

#### Site Network Topology

##### Requirements
1. Each site is modeled under a single **_nml:Topology_** instance. Similar to Provider Network, the Site Network topology may consist of one or a few switches as **_nml:Node_** instances in (**_nml:Topology_** -> **_nml:Node_** -> **_nml:BidirectionalPort_**) hierarchy, with each switch having its own **_nml:SwitchingService_** instance, or simply a single **_nml:SwitchingService_** instance in a (**_nml:Topology_** -> **_nml:BidirectionalPort_**) hierarchy. 
2. Most sites only require the **_nml:SwitchingService_** for Ethernet / VLAN services. An external facing **_nml:BidirectionalPort_** peers with a Provider Network or other site through the **_nml:isAlias_** property. In some cases a site may peer with multiple other domains but each peering must be through a different **_nml:BidirectionalPort_** instance. 
3. Layer-3/BGP routing is often defined at a Site. (**_mrs:RoutingService_** -> **_mrs:RoutingTable_** -> **_mrs:Route_**) statements should be used either directly under the **_nml:Topology_** instance or under a router **_nml:Node_** node. **_mrs:RoutingService_** and **_nml:SwitchingService_** can coexist under the same **_nml:Node_** (converged L2/L3 device).

##### Examples
* [MAX DRAGON w/ WIX SDX Topology](https://github.com/MAX-UMD/SENSE-Orchestrator/files/357854/max-dragon-model.ttl.txt)

#### Compute and Storage Servers

##### Requirements
1. A Bare-metal Compute Server **_nml:Node_** only describes computing properties such as **_mrs:num_core_**, **_mrs:memory_mb_**, **_mrs:disk_gb_** and **_mrs:disk_free_gb_**. 
2. A Compute **_nml:Node_** hosting VMs should define **_mrs:HypervisorService_**. A **_mrs:type_** property may be used to to indicate hypervisor types such as 'kvm', 'zen', 'vmware' etc. When a VM exists, it is defined as a sub-level **_nml:Node_** instance under the host **_nml:Node_** instance through **_nml:hasNode_** property, and also under the **_mrs:HypervisorService_** instance through **_mrs:providesVM_** property. It is optional to model the virtual/software switch (such as OVS) on the Compute **_nml:Node_** using **_nml:SwitchingService_**. In this case VM **_nml:Node_** virtual network interfaces (vNIC) will be modeled as **_nml:BidirectionalPort_** to include in the **_nml:SwitchingService_** instance. 
3. A Storage Server **_nml:Node_** should define **_mrs:StorageService_** for generic storage capability, which have storage related properties. Often the more specific **_mrs:BlockStorageService_** and/or **_mrs:ObjectStorageService_** can be defined instead. The former can provide **_mrs:Volume_** instances through **_mrs:providesVolume_** property. The latter can provide **_mrs:Bucket_** instances through **_mrs:providesBucket_** property. These services can also be associated with **_mrs:FileSystem_** instances to provide further modeling information about the storage system.
4. Network interfaces of a Compute or Storage server are modeled as **_nml:BidirectionalPort_** and connected to other **_nml:BidirectionalPort_** instances in the Site network topology through the  **_nml:isAlias_** property. 

##### Examples
* [ANL DTN Full Site](https://github.com/MAX-UMD/SENSE-Orchestrator/files/357943/anl-dtn-site.ttl.txt)
* The below is an excerpt for modeling one single DTN node as Storage Server. 
```
<urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov>
        a       <nml:Node> , owl:NamedIndividual ;
        <mrs:hasFileSystem>
                <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/mapper/vg0-var> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/mapper/vg0-root> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/mapper/vg0-tmp> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/sda1> ;
        <mrs:hasVolume>
                <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/mapper/vg0-root:localvolume> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/mapper/vg0-tmp:localvolume> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/sda1:localvolume> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/mapper/vg0-var:localvolume> ;
        <mrs:measurement>
                "cpu_usage=0.5"^^xsd:string ;
        <mrs:memory_mb>
                "48223.984375"^^xsd:double ;
        <mrs:num_core>
                "16"^^xsd:int ;
        <nml:hasBidirectionalPort>
                <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:nic-xeth0.2330> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:nic-xeth0.2420> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:nic-ib0> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:nic-xeth0.2200> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:nic-eth0> ;
        <nml:hasService>
                <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/mapper/vg0-var:blockstorageservice> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/mapper/vg0-tmp:blockstorageservice> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/mapper/vg0-root:blockstorageservice> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:datatransferservice-GridFTP> , <urn:ogf:network:rains.maxgigapop.net:mira-dtn:dtn03.pub.alcf.anl.gov:localfilesystem-/dev/sda1:blockstorageservice> .
```
* Modeling Compute Server the provides VMs is included in below Site Clouds examples.

#### Site Clouds

##### Requirements
1. Each cloud system is modeled as a sub-level **_nml:Topology_** on its own.
2. For a cloud, all its hosts should be modeled as **_nml:Node_** with **_mrs:HypervisorService_** as described in [Compute and Storage Servers] (#compute-and-storage-servers)->2.
3. Instantiation of per-project Virtual Tenant Network (VTN) are defined as **_nml:Topology_** instances under the cloud top **_nml:Topology_** instance. (**_nml:SwitchingService_** -> **_mrs:SwitchingSubnet_**) and (**_mrs:RoutingService_** -> **_mrs:RoutingTable_** -> **_mrs:Route_**) statements are associated with VTN to define layer-2 and layer-3 networking.  
4. The management plane of cloud network is assumed to connect to the Internet with a pool of fixed/floating public IPs defined as **_mrs:NetworkAddress_** instances to assign to the VMs. Proper **_mrs:RoutingTable_** and **_mrs:Route_** instances should be used to route a VTN to external / public network when applicable.
5. The data plane of cloud network will be modeled through one or cluster of switch **_nml:Node_** instances. Alternatively a single **_nml:SwitchingService_** instance under the cloud top **_nml:Topology_** instance can be used. Each data plane interface from the compute host (NIC) and from the VM (vNIC) should be included in the data plane **_nml:SwitchingService_** as **_nml:BidirectionalPort_**.
6. Site clouds may provide virtual functions on instantiated VM **_nml:Node_** instances. For example Single Root I/O Virtualization (SR-IOV) interfaces can be modeled through (**_mrs:HypervisorBypassInterfaceService_** -> **_mrs:providesVNic_**). Software switch such as OVS can be modeled through **_nml:SitchingService_**. Software router such as Quagga can be modeled through **_mrs:RoutingService_**.

##### Examples
* [MAX OpenStack On Premise Cloud](https://github.com/MAX-UMD/SENSE-Orchestrator/files/357962/max-rvtk-openstack.ttl.txt)
* Below is an excerpt for modeling the cloud as nml:Topology with a specific compute host nml:Node and a specific VM nml:Node provided through a specific mrs:HypervisorService.
```
<urn:ogf:network:openstack.com:openstack-cloud>
        a                         nml:Topology ;
        mrs:hasNetworkAddress     <urn:ogf:network:openstack.com:openstack-cloud:vpc+public:subnet+public:floatingip-inuse> , <urn:ogf:network:openstack.com:openstack-cloud:vpc+public:subnet+public:floatingip-pool> ;
        nml:hasBidirectionalPort  <urn:ogf:network:openstack.com:openstack-cloud:ucs-tor-sw:10g-dc> ;
        nml:hasNode               <urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute7> , <urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute6> , <urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute5> , <urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute4> , <urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute8> , <urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute3> , <urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute2> ;
        nml:hasService            <urn:ogf:network:openstack.com:openstack-cloud:ceph-rbd> , <urn:ogf:network:openstack.com:openstack-cloud:networkservice> , <urn:ogf:network:openstack.com:openstack-cloud:cinderservice> , <urn:ogf:network:openstack.com:openstack-cloud:ucs-fabric> , <urn:ogf:network:openstack.com:openstack-cloud:routingservice> ;
        nml:hasTopology           <urn:ogf:network:openstack.com:openstack-cloud:vpc+private> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=usfvs-32g-1> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=versastack-qa2> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=xitest2> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=anlvs> , <urn:ogf:network:openstack.com:openstack-cloud:vpc+public> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=versastack-qa1> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=usf-ps1> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=onostest> , <urn:ogf:network:openstack.com:openstack-cloud:ops-vtn=abstract> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=xitest7> .

<urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute8>
        a                         nml:Node ;
        nml:hasBidirectionalPort  <urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute8:sriov-pf> ;
        nml:hasNode               <urn:ogf:network:openstack.com:openstack-cloud:server+uva6> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=onostest:vm1> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:vm1> ;
        nml:hasService            <urn:ogf:network:openstack.com:openstack-cloud:host+rvtk-compute8:vmfex> , <urn:ogf:network:openstack.com:openstack-cloud:hypervisor+rvtk-compute8> .

<urn:ogf:network:openstack.com:openstack-cloud:hypervisor+rvtk-compute8>
        a               mrs:HypervisorService ;
        mrs:providesVM  <urn:ogf:network:openstack.com:openstack-cloud:server+uva6> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=onostest:vm1> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:vm1> .


<urn:ogf:network:openstack.com:openstack-cloud:hypervisor+rvtk-compute8>
        a               mrs:HypervisorService ;
        mrs:providesVM  <urn:ogf:network:openstack.com:openstack-cloud:server+uva6> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=onostest:vm1> , <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:vm1> .


<urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:vm1>
        a                         nml:Node ;
        mrs:type                  "flavor+ebeb9636-8675-42bb-b099-517505dd67a2" , "image+49d6ee90-9d7d-4afb-a90e-2716bb721f78" ;
        nml:hasBidirectionalPort  <urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:vm1:eth0> .


<urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest:vm1:eth0>
        a                      nml:BidirectionalPort ;
        mrs:hasNetworkAddress  <urn:ogf:network:openstack.com:openstack-cloud:subnet+public:floatingip+10.10.252.158> , <urn:ogf:network:openstack.com:openstack-cloud:subnet+urn:ogf:network:openstack.com:openstack-cloud:vpc=globustest-subnet0:fixedip+10.0.0.3> .
```