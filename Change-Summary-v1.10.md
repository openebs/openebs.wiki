## Status: Released on 15-May-2020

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

OpenEBS v1.10 deprecates the OpenEBS 0.9.x version. The steps to upgrade are [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades).

### Breaking Changes

**Note on NDM Container Image Tags:** Starting with the current release, the NDM container image tags will follow the same convention as other components. There will be no leading `v` in the tags. 

**Important Note on Jiva Volume upgrade:** If you are upgrading Jiva volumes from version 1.6 and 1.7. You must use these [pre-upgrade steps](https://github.com/openebs/charts/tree/master/scripts/jiva-tools) to check if your jiva volumes are impacted by [openebs/openebs#2956](https://github.com/openebs/openebs/issues/2956). If they are, please reach out to us on [Slack](support) or create an [GitHub issue](https://github.com/openebs/openebs/issues/new) for helping you with the upgrade.


### New Capabilities

- **[cStor]** Added support to restore a cStor Volume from remote backup into different namespace. [openebs/velero-plugin#72](https://github.com/openebs/velero-plugin/pull/72). 

  This feature makes use of the `namespace-mappings` capability of Velero. To restore in different namespace, run the following command:
  ```
  velero restore create --from-backup backup_name --restore-volumes=true --namespace-mappings source_ns:destination_ns
  ```
  For more detailed instructions, please check the documentation [here](https://github.com/openebs/velero-plugin#remote-backuprestore).

### Alpha Feature Updates

- **[Mayastor]** The first release of OpenEBS Mayastor developed using NVMe based architecture, targetted at addressing performance requirements of IO-intensive workloads is ready for alpha testing. For detailed instructions on how to get started with Mayastor please refer to this [Quickstart guide](https://github.com/openebs/Mayastor/blob/master/doc/quick.md). Mayastor 0.1.0 comes with the following capabilities: 
  - Creation of a Mayastor pool using block device attached to the node.
  - CSI driver for managing Mayastor Volumes.
  - Support for accessing the Mayastor Volumes using iSCSI and NBD
  - Kubernetes Custom Resources for Mayastor Pool and Volumes, and Mayastor Storage Volume” (MSV) showing the status of the Volume.
  - Support for Prometheus metrics and sample Grafana dashboard
  - Workload protection via n-way synchronous replication (experimental)
  - Shown to deliver significantly greater performance than Jiva and cStor engines

- **[ZFS Local PV]** For detailed instructions on how to get started with ZFS Local PV please refer to the [Quick start guide](https://github.com/openebs/zfs-localpv). ZFS Local PV has the following updates since its last release:
  - Added support to allow creating PVCs with `volumeMode: Block` [openebs/zfs-localpv#102](https://github.com/openebs/zfs-localpv/pull/102)
  - Added support for specifying custom (node) topology keys in StorageClass [openebs/zfs-localpv#94](https://github.com/openebs/zfs-localpv/pull/94). The details for configuring custom topology keys and using them with ZFS Local PV are [here](https://github.com/openebs/zfs-localpv/blob/master/docs/faq.md#6-how-to-add-custom-topology-key)
  - Enhanced the ZFS Local PV provisioning to remove the dependency on CSI VolumeAttachment objects, as it can introduce a delay in mounting on large scale setups. [openebs/zfs-localpv#85](https://github.com/openebs/zfs-localpv/pull/85).
  - Fixed an issue that could cause a data loss scenarios when a pod is deleted and the scheduler creates another pod onto the same node, while the unmount of the volume previous pod delete was not gracefully completed. [openebs/zfs-localpv#90](https://github.com/openebs/zfs-localpv/pull/90).
  - Added a simple Grafana Dashboard to display ZFS Volume and ZPOOL related metrics. [openebs/zfs-localpv#110](https://github.com/openebs/zfs-localpv/pull/110)
  - Enhanced the contributor and user documentation including process for importing a pre-existing ZFS volumes form the node. [openebs/zfs-localpv108](https://github.com/openebs/zfs-localpv/pull/108), [openebs/zfs-localpv#92](https://github.com/openebs/zfs-localpv/pull/92)

- **[cStor CSI and Enhanced Operators]** Active development is underway to provide CSI support for cStor. For current status and detailed instructions on how to get started with provisioning cStor with CSI Driver and Enhanced Operators, please refer to the [Quick start guide](https://github.com/openebs/cstor-operators). This project the following updates since its last release: 
  - Fixed an issue which could cause a cStor Volume to be stuck on the previous node, due to unsuccessful mount/umount and/or driver restarts (openebs/cstor-csi#85)[https://github.com/openebs/cstor-csi/pull/85]
  - Support for displaying the current status of cStor Pool via Kubernetes Status Conditions on cStor Pool Resource. (openebs/cstor-operators#31)[https://github.com/openebs/cstor-operators/pull/31]
  - Enhance the validations supported via the admission webhook
  - Add additional integration and unit tests. 


- **[NDM]** Added a feature in NDM to help with discovering partitions and virtual drives that don't have any uniquely identifiable attributes like a serial number or wwn. [openebs/node-disk-manager#386](https://github.com/openebs/node-disk-manager/pull/386). This feature makes use of the partition/filesystem id if it exists or will create a partition on an empty block device and use that partition id for unique identification. This feature is not yet ready for production use cases and can be enabled via a feature gate flag. The feature gate can be enabled by adding an additional arg (`--feature-gates=`) to NDM DaemonSet or via Helm flag `featureGates.GPTBasedUUID.featureGateFlag=GPTBasedUUID`

- **[Local PV Metrics]**  A generic Prometheus exporter for gathering Volume usage metrics for Local PV hostpath and device is now available for testing. You can find more instructions on how to configure and collect Local PV metrics [here](https://github.com/openebs/monitor-pv/). 

- **[Support for ARM images]** We have a lot of new users trying out the ARM images and reporting feedback. We need more support in helping build multi-arch support and running tests on different flavors of ARM. Please join our active contributor and user community on [Slack](#support)

- **[Support for PowerPC images]** We have NDM, Local PV Provisioner images ready to be tested. If you are interested in helping us take this forward, please join our active contributor and user community on [Slack](#support)

### Enhancements

- [cStor] Added support to tune the time that the cStor target should wait before marking its replica as unresponsive. By default, the cStor target pod disconnects a replica if the IO response is not received within 60 seconds. This can happen due to slow disks in cStor pools or slow connectivity between target pod and cStor pool pods. The tuning is available as an environment variable IO_MAX_WAIT_TIME in the `cstor-istgt` container of target pod. Edit target pod deployment under the `env` section of `cstor-istgt` container with below configuration:

  ```
              env:
              - name: IO_MAX_WAIT_TIME
                value: <desired timeout value>
  ```

  Please note that editing the target deployment will cause pod restart and may impact ongoing IOs. Ref: [openebs/istgt#324](https://github.com/openebs/istgt/pull/324)

- [cstor] Added support for using customizing the s3 profile when using multiple(different) s3 location to backup cstor volumes. The S3 profile to be used can be specified via the VolumeSnapshotLocation associated with the Backup as shown in this [example](https://github.com/openebs/velero-plugin/blob/master/example/06-volumesnapshotlocation.yaml). [openebs/velero-plugin#76](https://github.com/openebs/velero-plugin/pull/76)

- [Jiva] Added support to turn on persisting the replica logs onto the storage in case there are no mechanisms to collect and save the logs to a remote location. This feature will help in troubleshooting issues where replica pods undergo restarts and previous logs are lost. The feature can be turned on via pod exec and running the `jivactl` command as follows. 

  `jivactl logtofile enable --maxLogFileSize 1 --retentionPeriod 2 --maxBackups 4`
  
  [openebs/jiva#290](https://github.com/openebs/jiva/pull/290)

- [Jiva] Added support to fetch the current status of the replica rebuild. The status can be obtained via pod exec and running the following jiva command:

  `jivactl syncinfo`
  
  [openebs/jiva#297](https://github.com/openebs/jiva/pull/297)

- [Jiva] Added support to tune the timeout value for the replica rebuild to start. By default, the timeout is 30 seconds. In some cases where data is higher or the disks are slow, the response to initiate a sync request can take longer, which results in sync process to restart. The tuning is available as an environment variable `SYNC_HTTP_CLIENT_TIMEOUT` in `jiva` container of replica pod. Edit target pod deployment under the `env` section of `jiva` container with below configuration:
  ```
              env:
              - name: SYNC_HTTP_CLIENT_TIMEOUT 
                value: <desired timeout value>
  ```
  Please note that editing the target deployment will cause pod restart and may impact ongoing IOs. [openebs/jiva#301](https://github.com/openebs/jiva/pull/301)

- [cStor] The failure policy for the admission webhook was changed to true, to enable rejecting any invalid changes done to cStor Pool or Volume YAMLs. Additional validation has been added to reject deleting a PVC if snapshots exist. [openebs/maya#1672](https://github.com/openebs/maya/pull/1672), [openebs/maya#1669](https://github.com/openebs/maya/pull/1669). 

- [cStor] The feature to report cStor rebuild status on the cStorVolumeReplica resource has been enabled by default. [openebs/maya#1670](https://github.com/openebs/maya/pull/1670)

- [cStor] Add support to report errors in processing the CVR requests via the cStorVolumeReplica status. [openebs/maya#1670](https://github.com/openebs/maya/pull/1675)

- [Install] Added support to enable/disable the installations of CRDs from within the OpenEBS containers as part of their initialization. By default, the CRDs are installed. There may be some use cases where the user might decide to install the required CRDs outside of the code to restrict RBAC permissions provided to the OpenEBS Service Account. [openebs/node-disk-manager#421](https://github.com/openebs/node-disk-manager/pull/421), [openebs/maya#1693](https://github.com/openebs/maya/pull/1693). The CRD installation can be disabled by specifying the ENV variable `OPENEBS_IO_INSTALL_CRD` to false on OpenEBS API Server and NDM Operators or using the helm value `crd.enableInstall`

- [Release] There were several fixes and enhancements to the build and contributor docs to help with further customizations of the builds generated from the forked repository as well as automating the release of container images across different repositories. Travis scripts have been enhanced to automatically trigger the build on the dependent repositories. 

### Major Bug Fixes

- [cStor] Fixes an issue where the deletion of a failed Backup would cause a Panic to the Velero Plugin. [openebs/velero-plugin#79](https://github.com/openebs/velero-plugin/pull/79)
- [cStor] Fixes an issue where cStor restore would report status as successful, even though one of the replicas was not successfully restored. [openebs/maya#1682](https://github.com/openebs/maya/pull/1682)
- [cStor] Fixes an issue where pool online and offline were being reported against different Prometheus metrics labels. [openebs/maya#1678](https://github.com/openebs/maya/pull/1678)
- [Jiva] Fixes an issue where Jiva volumes can get into read-only while adding a secondary replica and the secondary replica takes a longer time to initializes its IO cache by reading all its sparse file.  [openebs/jiva#296](https://github.com/openebs/jiva/pull/296)
- [Jiva] Fixes an issue where Jiva replicas failed to connect to the target if there was a restart during the first initialization of the replica causing some partial replica configuration files to be created.  [openebs/jiva#291](https://github.com/openebs/jiva/pull/291)
- [NDM] Fixes an issue BlockDevice objects were getting created for transient devices. [openebs/node-disk-manager#410](https://github.com/openebs/node-disk-manager/pull/410)
- [NDM] Fixes an issue when a claimed BlockDevice resource could be accidentally deleted. [openebs/node-disk-manager#416](https://github.com/openebs/node-disk-manager/pull/416)
- [NDM] Fixes an issue where Filesystem Information was being added to the claimed Block Device resource, which would cause the NDM to skip the cleanup step once the Block Device is released. [openebs/node-disk-manager#386](https://github.com/openebs/node-disk-manager/pull/386)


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

* From 1.6.0, 1.7.0: OpenEBS v1.8 includes a critical fix (#2956) for Jiva volumes that are running in version 1.6 and 1.7. You must use these [pre-upgrade steps](https://github.com/openebs/charts/tree/master/scripts/jiva-tools) to check if your jiva volumes are impacted. If they are, please reach out to us on [OpenEBS Slack] (https://openebs-community.slack.com/messages/openebs-users/)  or [Kubernetes Slack #openebs channel](https://kubernetes.slack.com/messages/openebs/) for helping you with the upgrade.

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
