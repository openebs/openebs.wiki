
---

## Milestone 0.1 ( Status : Completed - Jan 25th 2017 ) 

### Scope
- Containerized Storage Controller
- Provide Block Storage over iSCSI
- Feasibility of running Storage Containers using Container Orchestration Platform (Nomad)
- Demonstrate the architecture for Storage High Availability
- Provide an CLI (maya) for setting up of OpenEBS Cluster and Provisioning OpenEBS Storage (VSM)

### Implementation Notes

The containerized storage controller is implemented by building on top of the efforts put in by the team at [Rancher Longhorn Apache 2.0 Project](https://github.com/rancher/longhorn). Longhorn was selected for its capabilities like,  running as containers, scale-out storage via its controller-replica concepts, block storage implementation with thin-provisioning and incremental snapshots. The changes made to the longhorn project by OpenEBS are maintained under OpenEBS Repository [openebs/longhorn](https://github.com/openebs/longhorn)

The iSCSI Block Storage was enabled by integrating [gostor/gotgt](https://github.com/gostor/gotgt). The changes made by the OpenEBS are being tracked under the OpenEBS Repository [openebs/gotgt](https://github.com/openebs/gotgt).

**jiva** is the name for Containerized Storage Controller. The required dependencies to enable running storage in containers are maintained under the  OpenEBS Repository [openebs/jiva](https://github.com/openebs/jiva). The Docker Images of Jiva are available at [DockerHub/OpenEBS](https://hub.docker.com/r/openebs/jiva/)

**maya** is the name for Storage Orchestration layer that is required for managing the Containerized Storage Containers.

maya has been designed to compliment the functionality offered by generic container orchestration engines like Kubernetes, DockerSwarm, Mesosphere, Nomad etc., maya will add storage specific orchestration intelligence. In this version, **maya** is implemented as an command-line tool that will route the requests to the Orchestration Engine [Hashicorp Nomad](https://github.com/hashicorp/nomad), selected for its ease of implementation.
