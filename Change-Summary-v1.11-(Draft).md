## Status: Released on 15-June-2020

---

**Important Announcement: OpenEBS Community Slack channels will be migrated to Kubernetes Slack Workspace by Jun 22nd**

In the interest of neutral governance, the OpenEBS community support via slack is being migrated from `openebs-community` slack (a free version of slack with limited support for message retention) to the following OpenEBS channels on [Kubernetes Slack](https://slack.k8s.io) owned by CNCF. 

- [#openebs](https://kubernetes.slack.com/messages/openebs/) channel for user discussions
- [#openebs-dev](https://kubernetes.slack.com/messages/openebs-dev/) for contributor discussions

The `#openebs-users` channel will be marked as read-only by _June 22nd_. 

More details about this migration can be found [here](https://github.com/openebs/openebs/issues/3053).

Given that `openebs-community` slack has been a neutral home for many vendors that are offering free and commercial support/products on top of OpenEBS, the workspace will continue to live on. These vendors are requested to create their own public channels and the information about those channels can be communicated to users via OpenEBS website by raising an issue/pr to https://github.com/openebs/website. 

---

- [openebs]  Add backup usecase for home user to adopters.md (eb338a1) (@kmova)
- [openebs]  adding Optoro to the Adopters (ad683a9) (@zadunn)
- [openebs]  Update adopters/users/meyskens/README.md (84e6bfb) (@kmova)

---


---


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

### Breaking Changes

- **Important Note on Jiva Volume upgrade:** If you are upgrading Jiva volumes from version 1.6 and 1.7. You must use these [pre-upgrade steps](https://github.com/openebs/charts/tree/master/scripts/jiva-tools) to check if your jiva volumes are impacted by [openebs/openebs#2956](https://github.com/openebs/openebs/issues/2956). If they are, please reach out to us on [Slack](#support) or create an [GitHub issue](https://github.com/openebs/openebs/issues/new) for helping you with the upgrade.

- **Important Note for contributors:** The contents of the [openebs/charts](https://github.com/openebs/charts) repository have been refactored as follows, to help with hosting OpenEBS helm charts using GitHub pages. 
  - A new branch called `gh-pages` is created that contains the downloadable YAMLs and scripts, which used to available under the main branch. 
  - The helm chart templates are moved to [openebs/charts](https://github.com/openebs/charts/tree/master/charts/openebs). Going forward the stable helm chart will be deprecated. 
  - Instructions for installing from the openebs helm charts can be found here. http://openebs.github.io/charts/



### New Capabilities

- **ZFS Local PV** is graduated to beta after receiving public references from [Optoro](https://github.com/openebs/openebs/tree/master/adopters/optoro), [Agones](https://github.com/openebs/openebs/tree/master/adopters/users/stevefan) and more from the community. ZFS Local PV supports the following features:
  - Dynamic provisioning of Local PVs backed by ZFS datasets. 
  - Enforced volume size limit
  - Thin provisioned
  - Access Modes of `ReadWriteOnce`
  - Volume modes - `Filesystem` and `Block`
  - Volume and ZPOOL metrics
  - Grafana Dashboard to monitory ZFS Volumes and Pools
  - Supports fsTypes: ZFS, ext4, xfs
  - Online expansion for fsTypes: ZFS, ext4, xfs
  - Snapshot and Clone 
  - Validated by users running on CentOS and Ubuntu. 

  For detailed instructions on how to get started with ZFS Local PV please refer to the [Quick start guide](https://github.com/openebs/zfs-localpv).

### Alpha Feature Updates

Alpha Features

- **[Mayastor]** Active development is underway on OpenEBS Mayastor developed using NVMe based architecture, targetted at addressing performance requirements of IO-intensive workloads is ready for alpha testing. For detailed instructions on how to get started with Mayastor please refer to this [Quickstart guide](https://github.com/openebs/Mayastor/blob/master/doc/quick.md). 
  Mayastor 0.2.0 comes with the following capabilities: 
  - **Rebuild Process**  - A rebuild mechanism has been added to Mayastor which, through the scheduling of multiple concurrent rebuild 'tasks', is able to bring a new child (i.e. replica) which is being added to an existing Nexus into a consistent state with its current children and into synchronization with the Nexus' front-end volume (i.e. Persistent Volume), thereby increasing/restoring workload protection levels.  It does so without disrupting workload IO. (*Known Limitation*: Any IO error encountered either at the source or destination child of a rebuild task will cause the rebuild process to halt and no attempt will be made to retry.  This will be addressed in a future release).
  - **NVMe-oF Support** - A Nexus can be created and shared (i.e. a front-end target established) using the NVMe protocol. (*Known Limitation*:  It is not currently possible to provision an NVMe-oF Nexus via CSI.  This functionality will be introduced in a future release).
  - **Mayastor Node (msn) CRD** - Introduced for the persistence and observability of Mayastor-enabled cluster node configuration and membership
  - **Mayastor-client** - A gRPC-based diagnostic and low-level configuration tool for Mayastor is introduced as a planned successor to the existing ```mctl``` utility.  It is expected that ```mctl``` will be deprecated in a future release.


- **[cStor CSI and Enhanced Operators]** Active development is underway to provide CSI support for cStor. For current status and detailed instructions on how to get started with provisioning cStor with CSI Driver and Enhanced Operators, please refer to the [Quick start guide](https://github.com/openebs/cstor-operators). This project the following updates since its last release: 
  - Added support for Backup/Restore via Velero Plugin
  - Added support for migration from SPC to CSPC
  - Added support for the upgrade of CSPC pools and CSI volumes. 
  - Add additional integration and unit tests. 

- **[NDM]** Added a feature in NDM to help with discovering partitions and virtual drives that don't have any uniquely identifiable attributes like a serial number or wwn. [openebs/node-disk-manager#386](https://github.com/openebs/node-disk-manager/pull/386). This feature makes use of the partition/filesystem id if it exists or will create a partition on an empty block device and use that partition id for unique identification. This feature is not yet ready for production use cases and can be enabled via a feature gate flag. The feature gate can be enabled by adding an additional arg (`--feature-gates=`) to NDM DaemonSet or via Helm flag `featureGates.GPTBasedUUID.featureGateFlag=GPTBasedUUID`

- **[Support for ARM images]** We have a lot of new users trying out the ARM images and reporting feedback. We need more support in helping build multi-arch support and running tests on different flavors of ARM. Please join our active contributor and user community on [Slack](#support)
  - Fixed the `openebs-operator-arm-dev.yaml` to point to correct ARM images. (charts#108) (@radicand)
  - Active development on support multi-arch images is in progress. Checkout [node-disk-manager#428](https://github.com/openebs/node-disk-manager/pull/428) (@xUnholy)


- **[Support for PowerPC images]** We have NDM, Local PV Provisioner images ready to be tested. If you are interested in helping us take this forward, please join our active contributor and user community on [Slack](#support)
  - Automated the generation of Local PV provisioner and linux-utils image for PowerPC via Travis jobs. [maya 1704]  [linux-utils#4](@Pensu)

- **[RawFile - Local PV]** We are working on a new type of Dynamic Local PV called [RawFile - Local PV](https://github.com/openebs/rawfile-localpv), backed by a single file as the block device, using Linux’s loop. This is aimed at addressing some of the concerns around quota management and metrics with hostpath Local PVs. To learn more about this new PV and to help with contributions, please reach out to [OpenEBS Contributor Community](#support). 

### Enhancements 
- [Helm Charts] Enhanced helm charts to make NDM `filterconfigs.state` configurable. (charts#107) (@fukuta-tatsuya-intec)
- [NDM] Added configuration to exclude rbd devices from being used for creating Block Devices (charts#111) (@GTB3NW)
- [NDM] Added support to delete any unused deprecated disk CRDs that might be in the cluster. (427) (@akhilerm)
- [NDM] Added support to display FSType information in Block Devices (#438) (@harshthakur9030)
- [ZFS Local PV] Enhance the contributor docs and fix go lint warnings. (#138) (#133) (@Icedroid)
- [ZFS Local PV] Enhance the custom resources like ZFS Volume and set the CRD version to V1. (#128, #140, #150) (@pawanpraka1)
- [ZFS Local PV] Enhance the way ZFS volumes are mounted (using ZFS legacy mount propertly) to allow for multiple mounts on a single node. (#151) (@pawanpraka1)
- [Release] There were several fixes and enhancements to the Travis build files to enable users to build OpenEBS container images from forked GitHub repos and push to custom Dockerhub registry. Please reach out to [OpenEBS Contributor community](#support) for more details. 
- [Build] Upgrade the Go projects [openebs/maya](https://github.com/openebs/maya), [openebs/zfs-localpv](https://github.com/openebs/zfs-localpv/) and [openebs/node-disk-manager](https://github.com/openebs/node-disk-manager) to use Go modules. - [maya#1711] (@vaniisgh), [node-disk-manager#434] (@harshthakur9030), [zfs-localpv #148](@prateekpandey14)

### Major Bug Fixes

- [ZFS Local PV] Fixes an issue where volumes meant to be filesystem datasets got created as zvols due to misspelt case for StorageClass parameter. The fix makes the StorageClass parameter spelling insensitive to case (#144) (@cruwe)
- [ZFS Local PV] Fixes an issue read-only option was not being set of ZFS volumes. (#137) (@pawanpraka1)
- [ZFS Local PV] Fixes an issue where incorrect pool name or other parameters in Storage Class would result in stale ZFS Volume CRs being created. (#121, #145) (@pawanpraka1)

- [cstor]  fix(cstor): Fix the value of CPU_SEQID. Fixes crash on arm64, optimization on amd64. (#309) (565eaeb) (@sgielen)
- [cstor]  fix(arm,build): changing ubuntu version in ARM cstor-base image (#310) (630567a) (@mynktl)
- [jiva]  fix(maxChainLen): maxChainLen to 1024, bug fix for MAX_CHAIN_LENGTH env (#309) (685cbdb) (@payes)
- [maya]  fix(cstor-pool-mgmt): reconcile even after deletion timestamp is set on CSP (#1695) (f07c9b9) (@mittachaitu)
- [maya]  fix(snapshot): ignore snapshot delete request for CSI volumes (d30965d) (@prateekpandey14)
- [maya]  fix(spc): validate SPC deletion request (#1710) (7e7df7d) (@mittachaitu)
- [maya]  fix(webhook): cleanup old resources from 1.0.0 release (#1696) (ae24e88) (@mynktl)
- [maya]  refact(exporter): handle concurrent scrape requests (#1698) (565dc1a) (@utkarshmani1997)
- [openebs-docs]  docs/prerequisites: use `systemctl --now` for `iscsid` service (#809) (bb7a8d5) (@mtmn)
- [openebs-docs]  Updating link for OpenEBS v1.10.0 (b834148) (@ShubhamB99)


### E2E Testing Updates

- [New Test] Verify provisioning of Local PV (device) on selected block device via Block Device Tagging [openebs/e2e-tests/310](https://github.com/openebs/e2e-tests/pull/310)
- [New Test] Verify ZFS Local PV upgrades. [openebs/e2e-tests/306](https://github.com/openebs/e2e-tests/pull/306)
- [New Test] Verify the high availability aspects of running ZFS Local PV CSI Controller component using multiple replicas. 
[openebs/e2e-tests/280](https://github.com/openebs/e2e-tests/pull/280)
- [New Test] Verify bulk volume upgrade functionality. [openebs/e2e-tests/276](https://github.com/openebs/e2e-tests/pull/276)
- [New Test] Verify that Jiva error logs persistence on replicas. [openebs/e2e-tests/305](https://github.com/openebs/e2e-tests/pull/305)
- [New Test] Verify that Jiva secondary replica will not cause IO disruptions due to long initialization times. [openebs/e2e-tests/317](https://github.com/openebs/e2e-tests/pull/317)
- [Enhance Test] Verify new cstor operators disk replacement functionality by introducing chaos during operation. [openebs/e2e-tests/308](https://github.com/openebs/e2e-tests/pull/308)
- [Enhance Test] Verify that Jiva pods launched to clear data after volume deletion are executed on nodes with tolerations. [openebs/e2e-tests/278](https://github.com/openebs/e2e-tests/pull/278)
- [Manaully Verified] Support for specifying custom-topology keys for ZFS Local PV
- [Manaully Verified] Support for volumeMode as Block for ZFS Local PV
- [Manaully Verified] Provisioning ZFS Local PVs at scale. Testing with 200 volumes+

- [e2e-tests]  add(experiment): Added e2e-test for zfspv-raw-block-volume support (#350) (fa5a65c) (@w3aman)
- [e2e-tests]  feat(experiment): Include support for backup using diff S3 profile (#372) (ed2a407) (@shashank855)
- [e2e-tests]  feat(experiment): Restore of remote backup in different namespace (#366) (9665085) (@shashank855)
- [e2e-tests]  feat(pool-chaos): Included a test case to kill the cspc pool-mgmt container (#370) (b505ea3) (@nsathyaseelan)
- [e2e-tests]  new(zfs-localpv): Functional/Validation test for custom-topology support for zfs-LocalPV (#364) (d74a0fa) (@w3aman)
- [e2e-tests]  refact(experiment): Refactored the docker/kubelet service failure test (#368) (1b0e98f) (@w3aman)
- [e2e-tests]  refact(experiment): refactor the jiva_replica_network_delay experiment (#373) (b527ab1) (@w3aman)
- [e2e-tests]  Refactor(Backup-Restore): Included util to perform post restore cstor actions (#369) (9fd110f) (@shashank855)
- [e2e-tests]  refactor(experiment): Added target_affinity_check env in target-failure experiment (#365) (febe01d) (@w3aman)
- [e2e-tests]  refactor(pool-creation): Modified the tasks to verify the cspi status in pool creation test case (#371) (5a3f2fd) (@nsathyaseelan)
- [e2e-tests]  refactor(script): Increase the timeout for cluster availability script (#382) (549a7d9) (@shashank855)
- [e2e-tests]  refactor[test]: Updated the rothreshold limit test case (#384) (a027474) (@nsathyaseelan)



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

**Note:** If you are on OpenEBS v1.8 or an earlier release, please be aware of the following changes when upgrading to 1.10. 

- The way Jiva volume-related Kubernetes objects (Jiva Target and Controller Deployment, Jiva Target Service) are deployed. These changes are required to [tighten RBAC policies for OpenEBS Service Account](https://github.com/openebs/openebs/pull/2850) and to better support Jiva volumes in production. For more details refer to the [Jiva Data Engine Enhancements](#enhancements). 

- [OpenEBS Velero plugin](https://github.com/openebs/velero-plugin) container image tag format has changed to specify only OpenEBS release version. For instance:
  * OpenEBS Velero plugin v1.10 will be available at `openebs/velero-plugin:1.10.0` 
  * OpenEBS Velero plugin earlier versions like v1.8 included the minimum velero version required like `openebs/velero-plugin:1.8.0-velero_1.0.0`. 

**Note:** As part of OpenEBS upgrade or installation, `maya-apiserver` pod will restart if NDM BlockDevice CRDs are not created before the creation of `maya-apiserver`. https://github.com/openebs/maya/pull/1381

### Install

#### Prerequisite to install
- Kubernetes 1.14+ is installed. If using Kubernetes 1.16+ then please use OpenEBS 1.8 and above.
- Make sure that you run the below installation steps with the cluster-admin context. The installation will involve creating a new Service Account and assigning it to OpenEBS components.
- Make sure that [iSCSI Initiator](https://docs.openebs.io/docs/next/prerequisites.html) is installed on all the Kubernetes nodes.
- Node-Disk-Manager (NDM) helps in discovering the devices attached to Kubernetes nodes, which can be used to create storage pools. If you like to exclude some of the disks from getting discovered, update the filters in [NDM Config Map](https://docs.openebs.io/docs/next/ugndm.html) to exclude paths before installing OpenEBS.
- NDM runs as a privileged pod since it needs to access the device information. Please make the necessary changes to grant access to run in privileged mode. For example, when running in RHEL/CentOS, you may need to set the security context appropriately. Refer [Configuring OpenEBS with selinux=on](https://blog.openebs.io/configuring-openebs-to-run-with-security-enhanced-linux-1e5a90a91da2)

#### Install using kubectl

```
kubectl apply -f https://openebs.github.io/charts/openebs-operator-1.10.0.yaml
```

#### Install using helm stable charts

```
helm repo update
helm install --namespace openebs --name openebs stable/openebs --version 1.10.0
```

For more details refer to the documentation at https://docs.openebs.io/

### Upgrade

The steps to upgrade are [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades). Kubernetes Job-based upgrades to version 1.10 are supported only from 1.0 or higher and follow a similar process as earlier releases.
- Upgrade OpenEBS Control Plane components.
- Upgrade Jiva PVs to 1.10, either one at a time or multiple volumes. Note that it is recommended to scale down the applications using Jiva volumes prior to upgrading. 
- Upgrade CStor Pools to 1.10 and its associated Volumes, one at a time or multiple volumes.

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

- Upgrade of alpha features like cStor Pools using new schema (CSPC), cStor CSI Driver, Jiva CSI Driver, MayaStor, and ZFS Local PV are not supported.

- A healthy volume(cStor or Jiva) which has a slow replica due to disk slowness or has huge network latency can cause volume read-only. In this case, a write IO to that slow replica takes more than 15-30 seconds to communicate with its controller which might cause disconnection from the initiator.

- Overprovisioning is enabled by default on cStor volumes. In case of application such as ElasticSearch, Postgresql  which uses `ext4` filesystem without unmap support and when a data is written and modified, `ext4` tends to use new blocks of storage without sending any delete (unmap) requests back to the underlying block storage - like cStor. This can be avoided by setting a configuration on storage class based on resource quota to set a limit on the sum of capacity allocated to all the PVCs to be within the available capacity of the underlying cStor Pools. Further details are tracked [here](https://github.com/openebs/openebs/issues/2855).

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