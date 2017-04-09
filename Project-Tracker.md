Our Milestones are determined by the feedback received from community via [Slack](slack.openebs.io), [Meetup](https://www.meetup.com/OpenEBS-Bangalore-Meetup/), [Github Issues](https://github.com/openebs/openebs/issues). 

This page will focus on the immediate milestone at hand! And will record the progress of the previous milestones. 

---

## Milestone 0.3 ( Status : In-progress - Due : June 2017 )

### Scope
- OpenEBS Hyper-converged with Kubernetes
- Usage documentation needs to be improved to provide a great user-experience.
- Support for adding additional disks as block-data-stores
- Support for running on Fedora
- Implement CI for running automated storage high-availability tests. 
- Provide usage examples for running Percona/MySQL and ElastiSearch Apps on OpenEBS Storage

---

## Milestone 0.2 ( Status : Completed - Apr 8th 2017)

### Scope
- Ability to consume OpenEBS storage from Kubernetes via Volume Plugin 
- Provide an easy option for users to deploy and use OpenEBS with Kuberentes
- (jiva) Enhance the storage capabilities - Snapshots, Backup/Restore to Amazon S3
- (maya) Enhance the maya cli with capabilities to monitor VSM status 

### Limitations
- For the Storage Containers, currently only host network option is enabled
- The storage has been tested only on Ubuntu at the time of release.
- Only dedicated OpenEBS deployment mode has been tested 

### Implementation Notes

A Kubernetes FlexVolume driver for OpenEBS [openebs/openebs~iscsi](https://github.com/openebs/openebs/tree/master/k8s/lib/plugin/flexvolume) has been implemented, which will allow the DevOps personnel to consume the storage by specifying the storage intent along side the application intent (example - pod yaml). The FlexVolume driver has to be installed on the Kubernetes Minion Nodes. 

A new service Maya-API-Server(m-apiserver), is implemented that will receive the requests from FlexVolume Plugin for -  getting already provisioned VSM details or to provision a new VSM. This is maintained in a separate repository [openebs/m-apiserver](https://github.com/openebs/mayaserver). The DevOps personnel setting up the OpenEBS cluster, can customize the VSM options like - network cidr for storage containers, directory persisting block data etc., 

To help with easily getting started with OpenEBS, Kubernetes 1.5.5 and OpenEBS 0.2 vagrant boxes (currently for virtualbox) have been created. The Kubernetes boxes come with kubeadm and k8s components installed along with the OpenEBS FlexVolume driver and some sample pods specs. The steps to deploy using vagrant are listed [here](https://github.com/openebs/openebs/blob/master/k8s/dedicated/tutorial-ubuntu1604-vagrant.md).

(jiva), the data protection capabilities like incremental snapshots and backup/restore to Amazon S3 have been verified to be available in the containerized storage controller. The storage controller also provides an enhanced API to manage snapshots and backups. In the future releases, these will be made available through the maya cli or through the application intent/spec file. There have been some enhancements to make the storage controller resilient against the node failures and storage container restarts.

(maya cli) has been enhanced to manage m-apiserver installation and configuration on the maya-master nodes. A new capability (maya vsm-stats) has been implemented to monitor the status of the VSM. 

In addition to the above, we have a started a new project [openebs/test-storage](https://github.com/openebs/test-storage), that enabled us to implement the initial cut of the CI for the storage container changes. This project currently supports basic templates read/write tests with vdbench and fio. 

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
