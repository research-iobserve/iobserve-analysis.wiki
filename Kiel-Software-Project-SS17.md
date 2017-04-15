In this year's master project, we address three tasks to achieve a better modularized and integrated analysis for iObserve. 

# Tasks

## Development of a Software-Knowledge-Repository

Until now, the analysis uses files to store information about the observed system. This has the disadvantage that when different analyses want to read and modify the information simultaneously, information might get lost or is overwritten. To solve this issue, we need a **knowledge repository** which is able to handle concurrent access and different versions of the system. We propose to use Neo4J to serialize and query the information.

- Neo4J https://neo4j.com/
- CRUD https://en.wikipedia.org/wiki/Create,_read,_update_and_delete
- Palladio https://sdqweb.ipd.kit.edu/wiki/Palladio_Component_Model

Note: Palladio packages are available in the iobserve-repository

## Integration of the Deployment Visualization and Analysis

The iObserve analysis already has filters to handle deployments and undeployments as well as allocations and deallocations, which modify the model in the central knowledge repository. However, these filters cannot talk to the deployment visualization. Furthermore, the visualization lacks information on performance and other qualities, which can also be visualized. Finally, the visualization must be extended to be able to represent user groups (as elements of the deployment and architecture) and connected to the user-behavior visualization. 

Related repositories:
- Deployment visualization https://github.com/research-iobserve/iobserve-ui-deployment
- User behavior visualization https://github.com/research-iobserve/iobserve-ui-user-behavior
- Analysis architecture

## Collection of Allocation and Resource Utilization via SNMP

Beside deployments and allocations, iObserve must be able to collect resource utilization of hosts and also network devices. Therefore, Kieker must be supplemented to support for SNMPv2/3 and be able to retrieve SNMP messages and map them to Kieker records.
In addition it should be possible to activate and deactivate SNMP monitoring.

Additional information can be found here:
- Create an SNMP client http://www.jitendrazaa.com/blog/java/snmp/create-snmp-client-in-java-using-snmp4j
- http://www.friendlysnmp.org/Overview.php
- Oracle documentation on Java SNMP support http://docs.oracle.com/javase/7/docs/technotes/guides/management/snmp.html
- Create an SNMP server http://www.jitendrazaa.com/blog/java/snmp/creating-snmp-agent-server-in-java-using-snmp4j/
- SNMP specfication https://tools.ietf.org/html/rfc1213

Main goals are:
- a reader for SNMP messages which allows to map SNMP messages to onto Kieker records.
- an abstract Kieker agent, which can be extended/subclassed to be able to send specific monitoring data via SNMP.
