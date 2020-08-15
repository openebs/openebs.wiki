## Status: Released on 15-Aug-2020

### Table of contents
- [Security Vulnerabilities Fixed](#security-vulnerabilities-fixed)
- [Deprecated Releases or Features](#deprecated-releases-or-features)
- [Breaking Changes](#breaking-changes)
- [New Capabilities](#new-capabilities)
- [Alpha Feature Updates](#alpha-feature-updates)
- [Enhancements](#enhancements)
- [Major Bug Fixes](#major-bug-fixes)
- [E2E Testing Updates](#e2e-testing-updates)
- [E2E Platform Updates](#e2e-platform-updates)
- [Backward Incompatibilities](#backward-incompatibilities)
- [Install](#install)
- [Upgrade](#upgrade)
- [Uninstall](#uninstall)
- [Limitations / Known Issues](#limitations--known-issues)
- [Support](#support)


### Security Vulnerabilities Fixed

None

### Deprecated Releases or Features 

Releases prior to 1.0 have been deprecated. The steps to upgrade are [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades).

The minimum recommended velero version to be used with OpenEBS is 1.4.0 or higher.

### Breaking Changes

- **Important Note for OpenEBS Helm Users:** The repository https://github.com/helm/charts is being [deprecated](https://github.com/helm/charts#status-of-the-project). All the charts are now being moved to Helm Hub or to project-specific repositories. OpenEBS charts have migrated to [openebs/charts](https://github.com/openebs/charts) repository. Starting with 1.12.0, openebs can be installed via the following helm commands: 
  ```
  helm repo add openebs https://openebs.github.io/charts
  helm repo update
  helm install --namespace openebs --name openebs openebs/openebs
  ```

- **Important Note on Jiva Volume upgrade:** If you are upgrading Jiva volumes from version 1.6 and 1.7. You must use these [pre-upgrade steps](https://github.com/openebs/charts/blob/gh-pages/scripts/jiva-tools/) to check if your jiva volumes are impacted by [openebs/openebs#2956](https://github.com/openebs/openebs/issues/2956). If they are, please reach out to us on [Slack](#support) or create an [GitHub issue](https://github.com/openebs/openebs/issues/new) for helping you with the upgrade.


### New Capabilities

* **[cStor CSI and Enhanced Operators]** have graduated to beta. We recommend that the new cStor Pools be created with CSPC schema that automates the pool and volume expansion operations. Kubernetes 1.17 or higher is required to use this feature. In addition to supporting all the features of SPC based cStor pools, the CSPC ( cStor Storage Pool Cluster) enables the following: 
  - cStor Pool expansion by adding block devices to CSPC YAML
  - Replace a block device used within cStor pool via editing the CSPC YAML
  - Scale-up or down the cStor volume replicas via editing cStor Volume Config YAML
  - Expand Volume by updating the PVC YAML
  
  For instructions on getting started with creating cStor Pools using the new operators, refer [cStor operators quick start guide](https://github.com/openebs/cstor-operators/blob/master/README.md). For migrating from SPC to new operators, you can refer to [migration guide](https://github.com/openebs/upgrade/blob/master/docs/migration.md). 

- **[NDM]** has been enhanced to support discovering partitions and virtual drives that don't have any uniquely identifiable attributes like a serial number or wwn. This was initially introduced in v1.10 as alpha. Once the OpenEBS is upgraded to 2.0, the older block devices will be automatically upgraded to use the new UUID feature. The older virtual block devices will be marked as inactive and new block devices will be created that make use of the new UUID generation logic. For more details on how this feature work, refer to the [design note](https://github.com/openebs/openebs/pull/2666). 



### Alpha Feature Updates

- **[Mayastor]** Active development is underway on [OpenEBS Mayastor](https://github.com/openebs/Mayastor/releases) developed using NVMe based architecture, targetted at addressing performance requirements of IO-intensive workloads is ready for alpha testing. For detailed instructions on how to get started with Mayastor please refer to this [Quickstart guide](https://github.com/openebs/Mayastor/blob/develop/deploy/README.md). Mayastor is currently at version 0.3.0. In the current release, several new capabilities have been added:
  - *Automatic Replica Replacement*  - A Replica which has entered the "Faulted" state will be automatically replaced by the control plane, subject to there being available spare capacity in an appropriate Pool.  The content of the replacement Replica will be 'rebuilt', i.e. made consistent with the other Replicas of that Nexus.  This occurs without a significant impact upon workload I/O.
  - *NVMe-oF Support* - The Mayastor CSI plugin can provision Persistent Volumes which are mounted on worker nodes over NVMe-oF,  by specifying this transport type option in the corresponding StorageClass. (This functionality is made conditional upon kernel-mode NVMe-oF initiator support, necessitating the use of kernel version 5.1 or greater).
  - *Block Mode* - Persistent Volumes now support raw block access:  ```volumeMode: block``` 
  - *Direct Device Access* - Mayastor Pools now support direct (host kernel independent) access to block device members, reducing abstraction overhead for high-performance devices.  The Mayastor Pool CRD accepts the previous form e.g. ```disks: ["/dev/sdx"]```, in addition to  a new URI format e.g. ```disks: ["nvmf://10.240.0.4:8420/...etc"]```  


- **[Support for ARM images]** In this release added support for Multi-arch images for NDM components. Thanks to @xUnholy. We are in the process of adding the multi-arch support to other repositories in the upcoming release. We have a lot of new users trying out the ARM images, providing feedback, and helping with adding new features. We need more support/help with running tests on different flavors of ARM. If you would like to help out, please join us on [Slack](#support). You can use this [YAML](http://openebs.github.io/charts/openebs-operator-arm-dev.yaml) to install Dynamic Local PV provisioner for your ARM64 nodes. 

- **[Support for PowerPC images]** We have NDM, Local PV Provisioner images ready to be tested. If you are interested in helping us take this forward, please join our active contributor and user community on [Slack](#support). You can use this [YAML](http://openebs.github.io/charts/openebs-operator-lite-ppc64le.yaml) to install Dynamic Local PV provisioner for your power nodes. 

- **[RawFile - Local PV]** We are working on a new type of Dynamic Local PV called [RawFile - Local PV](https://github.com/openebs/rawfile-localpv), backed by a single file on host filesystem as the block device, using Linux’s loop. This is aimed at addressing some of the concerns around quota management and metrics with hostpath Local PVs. To learn more about this new PV and to help us develop this feature, please reach out to [OpenEBS Contributor Community](#support).

### Enhancements 
- [Jiva] Enhanced the Jiva target controller to track the internal snapshots and re-claim the space. [jiva#321](https://github.com/openebs/jiva/pull/321) (@payes)
- [Build] Refactor and add multi-arch image generation support on the linux-utils repo. [linux-utils#5](https://github.com/openebs/linux-utils/pull/5) (@akhilerm)
- [Provisioners] Support for enabling/disabling leader election mechanism which involves interacting with kube-apiserver. In deployments where provisioners are configured with single replicas, the leader election can be disabled. The default value is enabled. The configuration is controlled via environment variable "LEADER_ELECTION" in operator yaml or via helm value (enableLeaderElection). 


### Major Bug Fixes

- [NDM] Fixes an issue where NDM would fail to wipe the filesystem of the released sparse block device. [node-disk-manager#463](https://github.com/openebs/node-disk-manager/pull/463) (@akhilerm)
- [ZFS Local PV] Fixes an issue with the mounting of XFS cloned volume. [zfs-localpv#180](https://github.com/openebs/zfs-localpv/pull/180) (@pawanpraka1)
- [ZFS Local PV] Fixes an issue when PV with fsType: ZFS will fail if the capacity is not a multiple of record size specified in StorageClass. [zfs-localpv#191](https://github.com/openebs/zfs-localpv/pull/191) (@pawanpraka1)

### E2E Testing Updates

- [New Test - cStor CSPC/CSI] Validate that blockdevice can be reused across pool creations [e2e-tests#463](https://github.com/openebs/e2e-tests/pull/463) (@nsathyaseelan)
- [New Test - cStor CSPC/CSI] Validate that pool creation is blocked by admission server when the blockdevice is in claimed state [e2e-tests#467](https://github.com/openebs/e2e-tests/pull/467) (@nsathyaseelan)
- [New Test - cStor CSPC/CSI] Validate that pool deletion is blocked by admission server when the pool has volumes in it [e2e-tests#292](https://github.com/openebs/e2e-tests/pull/292) (@nsathyaseelan)
- [New Test - ZFS Local PV] Validate support for ZFS PV with shared mount. [e2e-tests#457](https://github.com/openebs/e2e-tests/pull/457) (@w3aman)
- [Enhance Test - cStor CSPC/CSI] Validate node failure test for cStor CSI volumes. [e2e-tests#470](https://github.com/openebs/e2e-tests/pull/470) (@nsathyaseelan)
- [Enhance Test - Block Local PV] Validate that reconciliation of NDM to block device works, if the block device is tagged post PVC creation. [e2e-tests#460](https://github.com/openebs/e2e-tests/pull/460)(@w3aman)
- [Enhance Test - Jiva] Validate internal snapshots are deleted and space is relcaimed. [e2e-tests#469](https://github.com/openebs/e2e-tests/pull/469) (@shashank855)
- [Manual Test - ZFS Local PV] Validate that when ZFS Local PV with fsType as ZFS, the capacity is rounded to the next multiple of record size. 
- [Manual Test - cStor CSPC] Validate Application pod target affinity is honored.
- [Manual Test - cStor CSPC] Validate cStor Pools and Volumes can recover from kubelet service failure and container runtime failures. 


### E2E Platform Updates

Automated end-to-end tests are executed using the GitLab runner. The following platforms were verified. 

- Kubernetes 1.15.2, 1.16.1, 1.17.2
- OpenShift 4.2 
- Konvoy V1.2.3

### Backward Incompatibilities

This release removes the support for managing volumes that are in OpenEBS 0.9.x version or earlier. Please upgrade your volumes in versions 0.9.0 or earlier to 1.0, before upgrading to this release

For releases prior to 1.0, please refer to the respective release notes and upgrade steps.

* From 1.0.0: None.

* From 1.2:  If the status of CSP is either in `Init` or `PoolCreationFailed`, then `cstor-pool-mgmt` container in pool pod will attempt to create the pool. So, when there is a need to re-create pool for the same CSP due to ephemeral storage, CSP CR related to this pool needs to be edited to set `status.phase` as `Init`. As part of reconciliation, `cstor-pool-mgmt` container of pool pod will attempt to recreate the pool. Refer [openebs/maya#1401](https://github.com/openebs/maya/pull/1401) for more details.

* From 1.3.0: None

* From 1.4.0: None

* From 1.5.0: Dumping cores have been disabled by default for cStor pool and NDM DaemonSet pods. This can be enabled by setting an ENV variable `ENABLE_COREDUMP` to `1`. The ENV setting can be added in cStor pool deployment for dumping core for cStor pool pod and the ENV setting can be added in NDM DaemonSet spec for dumping core for NDM DaemonSet pods.

* From 1.6.0, 1.7.0: OpenEBS v1.8 includes a critical fix (#2956) for Jiva volumes that are running in version 1.6 and 1.7. You must use these [pre-upgrade steps](https://github.com/openebs/charts/tree/master/scripts/jiva-tools) to check if your jiva volumes are impacted. If they are, please reach out to us on [OpenEBS Community](#support) for helping you with the upgrade.

* From 1.8.0, 1.9.0, 1.10.0: None

* From 1.11.0: If you have installed openebs using helm stable/openebs repository, please change to openebs/openebs repo. 

* From 1.12.0: None

**Important Notes:** If you are on OpenEBS v1.8 or an earlier release, please be aware of the following changes when upgrading to 1.10. 

- The way Jiva volume-related Kubernetes objects (Jiva Target and Controller Deployment, Jiva Target Service) are deployed. These changes are required to [tighten RBAC policies for OpenEBS Service Account](https://github.com/openebs/openebs/pull/2850) and to better support Jiva volumes in production. For more details refer to the [Jiva Data Engine Enhancements](#enhancements). 

- [OpenEBS Velero plugin](https://github.com/openebs/velero-plugin) container image tag format has changed to specify only OpenEBS release version. For instance:
  * OpenEBS Velero plugin v1.10 will be available at `openebs/velero-plugin:1.10.0` 
  * OpenEBS Velero plugin earlier versions like v1.8 included the minimum velero version required like `openebs/velero-plugin:1.8.0-velero_1.0.0`. 

Also, as part of OpenEBS upgrade or installation, `maya-apiserver` pod will restart if NDM BlockDevice CRDs are not created before the creation of `maya-apiserver`. https://github.com/openebs/maya/pull/1381

### Install

#### Prerequisite to install

- Kubernetes 1.14+ is installed. If using Kubernetes 1.17+ then please use OpenEBS 2.0.0 and above.
- Make sure that you run the below installation steps with the cluster-admin context. The installation will involve creating a new Service Account and assigning it to OpenEBS components.
- Make sure that [iSCSI Initiator](https://docs.openebs.io/docs/next/prerequisites.html) is installed on all the Kubernetes nodes.
- Node-Disk-Manager (NDM) helps in discovering the devices attached to Kubernetes nodes, which can be used to create storage pools. If you like to exclude some of the disks from getting discovered, update the filters in [NDM Config Map](https://docs.openebs.io/docs/next/ugndm.html) to exclude paths before installing OpenEBS.
- NDM runs as a privileged pod since it needs to access the device information. Please make the necessary changes to grant access to run in privileged mode. For example, when running in RHEL/CentOS, you may need to set the security context appropriately. Refer [Configuring OpenEBS with selinux=on](https://blog.openebs.io/configuring-openebs-to-run-with-security-enhanced-linux-1e5a90a91da2)

#### Install using kubectl

```
kubectl apply -f https://openebs.github.io/charts/2.0.0/openebs-operator.yaml
```

#### Install using helm stable charts

```
helm repo update
helm install --namespace openebs --name openebs openebs/openebs --version 2.0.0
```

For more details refer to the documentation at https://docs.openebs.io/

### Upgrade

The steps to upgrade are [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades). Kubernetes Job-based upgrades to version 2.0 are supported only from 1.0 or higher and follow a similar process as earlier releases.
- Upgrade OpenEBS Control Plane components.
- Upgrade Jiva PVs to 2.0, either one at a time or multiple volumes. Note that it is recommended to scale down the applications using Jiva volumes prior to upgrading. 
- Upgrade CStor Pools (SPC) to 2.0 and its associated Volumes, one at a time or multiple volumes.
- Migrate to CStor Pools and Volumes from SPC/external-provisioner to CSPC/CSI Driver after SPC pools and volumes from 1.10 or higher. 

For upgrading from releases prior to 1.0, please refer to the respective release upgrade [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades).

### Uninstall

The recommended steps to uninstall are: 

- delete all the OpenEBS PVCs that were created
- delete all the SPCs (in case of cStor)
- ensure that no volume or pool pods are pending in terminating state `kubectl get pods -n <openebs namespace>`
- ensure that no openebs cStor volume custom resources are present `kubectl get cvr -n <openebs namespace>`
- delete all openebs related StorageClasses.
- delete the openebs either via `helm purge` or `kubectl delete`
  
Uninstalling  OpenEBS doesn't automatically delete the CRDs that were created. If you would like to remove  CRDs and the associated objects completely, run the following commands:

    ```
    kubectl delete crd castemplates.openebs.io
    kubectl delete crd cstorpools.openebs.io
    kubectl delete crd cstorvolumereplicas.openebs.io
    kubectl delete crd cstorvolumes.openebs.io
    kubectl delete crd runtasks.openebs.io
    kubectl delete crd upgradetasks.openebs.io
    kubectl delete crd storagepoolclaims.openebs.io
    kubectl delete crd storagepools.openebs.io
    kubectl delete crd volumesnapshotdatas.volumesnapshot.external-storage.k8s.io
    kubectl delete crd volumesnapshots.volumesnapshot.external-storage.k8s.io
    kubectl delete crd disks.openebs.io
    kubectl delete crd blockdevices.openebs.io
    kubectl delete crd blockdeviceclaims.openebs.io
    kubectl delete crd cstorbackups.openebs.io
    kubectl delete crd cstorrestores.openebs.io
    kubectl delete crd cstorcompletedbackups.openebs.io
    kubectl delete crd cstorvolumeclaims.openebs.io
    kubectl delete crd cstorpoolclusters.openebs.io
    kubectl delete crd cstorpoolinstances.openebs.io
    ```

**Note:** As part of deleting the Jiva Volumes - OpenEBS launches scrub jobs for clearing data from the nodes. The completed jobs need to be cleared using the following command: 
    ```
    kubectl delete jobs -l openebs.io/cas-type=jiva -n <namespace>
    ```

### Limitations / Known Issues

For a more comprehensive list of open issues uncovered through e2e and community testing, please refer to GitHub [open issues](https://github.com/openebs/openebs/labels/release-note%2Fopen). Here is a quick summary of common known issues. 

- The current version of OpenEBS cStor is not optimized for performance-sensitive applications.

- Upgrade of alpha features like cStor Pools using new schema (CSPC), cStor CSI Driver, Jiva CSI Driver, and Mayastor are not supported.

- A healthy volume(cStor or Jiva) which has a slow replica due to disk slowness or has huge network latency can cause volume read-only. In this case, a write IO to that slow replica takes more than 15-30 seconds to communicate with its controller which might cause disconnection from the initiator.

- Overprovisioning is enabled by default on cStor volumes. In case of application such as ElasticSearch, Postgresql which uses `ext4` filesystem without unmap support and when a data is written and modified, `ext4` tends to use new blocks of storage without sending any delete (unmap) requests back to the underlying block storage - like cStor. This can be avoided by setting a configuration on storage class based on resource quota to set a limit on the sum of capacity allocated to all the PVCs to be within the available capacity of the underlying cStor Pools. Further details are tracked [here](https://github.com/openebs/openebs/issues/2855).

- cStor volume will be offline when ReplicationFactor is not greater than 50% and then cStor volume will not come online automatically and then reconstructing data to recovered replicas. It requires manual steps to make the volume online and reconstruct the data to the replaced replicas from a healthy replica once the cStor volume is online.

- If a pending PVC related to openebs-device StorageClass is deleted, there are chances of getting stale BDCs which ends up consuming BDs. You have to manually delete the BDC to reclaim it.

- In OpenShift 3.10 or above, NDM daemon set pods and NDM operators will not be upgraded if the NDM daemon set's DESIRED count is not equal to the CURRENT count. This may happen if `nodeSelectors` have been used to deploy OpenEBS related pods OR if master/other nodes have been tainted in the k8s cluster.

- Jiva Controller and Replica pods are stuck in the Terminating state when any instability with the node or network happens and the only way to remove those containers is by using docker rm -f on the node. https://github.com/openebs/openebs/issues/2675

- cStor Target or Pool pods can at times be stuck in a Terminating state. They will need to be manually cleaned up using kubectl delete with a 0 sec grace period. Example: kubectl delete deploy -n openebs --force --grace-period=0

- cStor pool pods can consume more memory when there is continuous load. This can cross the memory limit and cause pod evictions. It is recommended that you create cStor pools by setting the Memory limits and requests.

- Jiva Volumes are not recommended if your use case requires snapshots and clone capabilities.

- Jiva Replicas use a sparse file to store the data. When the application causes too many fragments (extents) to be created on the sparse file, the replica restart can cause replica to take a longer time to get attached to the target. This issue was seen when there were 31K fragments created.

- Jiva Replicas use a sparse file to store the data. On every restart of the controller or the replica, a new sparse file is created per replica. Long-running Jiva volumes can end up consuming more disk space as the number of sparse files per replica starts increasing. 

- Volume Snapshots are dependent on the functionality provided by Kubernetes. The support is currently alpha. The only operations supported are:
   - Create Snapshot, Delete Snapshot, and Clone from a Snapshot. The creation of the Snapshot uses a reconciliation loop, which would mean that a Create Snapshot operation will be retried on failure until the Snapshot has been successfully created. This may not be a desirable option in cases where Point in Time snapshots are expected.

- If you are using the K8s version earlier than 1.12, in certain cases, it will be observed that when the node hosting the target pod is offline, the target pod can take more than 120 seconds to get rescheduled. This is because target pods are configured with Tolerations based on the Node Condition, and TaintNodesByCondition is available only from K8s 1.12. If running an earlier version, you may have to enable the alpha gate for TaintNodesByCondition. If there is an active load on the volume when the target pod goes offline, the volume will be marked as read-only.

- If you are using K8s version 1.13 or later, that includes the checks on ephemeral storage limits on the Pods, there is a chance that OpenEBS cStor and Jiva pods can get evicted - because there are no ephemeral requests specified. To avoid this issue, you can specify the ephemeral storage requests in the storage class or storage pool claim. (https://github.com/openebs/openebs/issues/2294)

- When the disks used by a cStor Pool are detached and reattached, the cStor Pool may miss detecting this event in certain scenarios. Manual intervention may be required to bring the cStor Pool online. (https://github.com/openebs/openebs/issues/2363)

- When the underlying disks used by cStor or Jiva volumes are under disk pressure due to heavy IO load, and if the Replicas take longer than 60 seconds to process the IO, the Volumes will get into Read-Only state. In 0.8.1, logs have been added to the cStor and Jiva replicas to indicate if IO has longer latency. (https://github.com/openebs/openebs/issues/2337)

- LocalPV RawBlock volumes are not supported when the application container is running in privileged mode.

- An application may go into the read-only state during the Jiva upgrade if multipath support is enabled on the Nodes. It requires manual login of iscsi on the node where the application pod is running or scheduling of the application onto another node to make the application into running state.

### Support

- Sign up for OpenEBS Community Support on [Kubernetes Slack](https://slack.k8s.io)
    - Already signed up? Head to our user discussions at [#openebs](https://kubernetes.slack.com/messages/openebs/)
    - Would you like to contribute to the OpenEBS project? Head to our contributor discussions at [#openebs-dev](https://kubernetes.slack.com/messages/openebs-dev/)
- Raise an [issue](https://github.com/openebs/openebs/issues/new)
- Join our OpenEBS CNCF Mailing lists
  - For OpenEBS project updates, subscribe to [OpenEBS Announcements](https://lists.cncf.io/g/cncf-openebs-announcements)
  - For interacting with other OpenEBS users, subscribe to [OpenEBS Users](https://lists.cncf.io/g/cncf-openebs-users)
- Join [Community Meetings](https://github.com/openebs/openebs/tree/master/community)