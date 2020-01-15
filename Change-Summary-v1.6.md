## Status: Completed on 15-January-2020

### Table of contents
- [Security Vulnerabilities Fixed](#security-vulnerabilities-fixed)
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

### Breaking Changes

None

### New Capabilities

- [Local PV] Add support for provisioning Local PV hostpath and device on nodes that are tainted. Local PV uses helper pods to create or cleanup Local PVs. This feature allows Local PV provisioner to dynamically fetch the taints applied to a node and add them as tolerations to the helper pods. https://github.com/openebs/maya/pull/1560 https://github.com/openebs/node-disk-manager/pull/364

- [Jiva] Enhance the Jiva Replica rebuild process that is triggered after a replica is restarted. Jiva data is stored in a series of snap files. Instead of syncing all the snap files after the jiva replica is restarted, only those snaps that have changed will be re-synced.  https://github.com/openebs/jiva/pull/260

- [Jiva] Enhance the Jiva Replica rebuild process in case of a jiva controller restart. When Jiva controller is in the process of rebuilding one of the replicas, if an healthy replica tries to join the controller, the controller will ignore the request till the current rebuild process is completed. This process has been optimized to pause the existing rebuild process when an healthy replica arrives. After attaching the healthy replica and marking the volume as read-write (or healthy), the rebuild process on the unhealthy replica is started. https://github.com/openebs/jiva/pull/261, https://github.com/openebs/jiva/pull/263

- [Helm] In order to run in namespace other than kube-system on cluster with PSP enabled, we need to allow openebs serviceaccount to launch privileged containers. https://github.com/helm/charts/pull/19837


### Alpha Feature Updates

- [cStor] Add support to build ARM based containers for cStor control plane components like cstor-pool-mgmt, cstor-volume-mgmt and m-exporter.  https://github.com/openebs/maya/pull/1561
 
- [ZFS Local PV] Enhanced the ZFS Local PV with following capabilities:
  - Added support to configure the ZFS Local PV CSI Driver to be configured in HA mode. The default is set to 1, but users can change the replica count. https://github.com/openebs/zfs-localpv/pull/31
  - Added support for reporting PV metrics via the CSI driver. Also added samples to collect and setup alerts using prometheus and alert manager. https://github.com/openebs/zfs-localpv/pull/27
  - Added new e2e tests to travis to verify the change in ZFS settings. https://github.com/openebs/zfs-localpv/pull/24

- [cStor CSI volume] Enhanced the cStor CSI Driver and Pools based on the new schema with the following:
  - Add support for configuring volume policies such as tolerations, nodeSelector , priorityClass, resourceLimits for main and sidecar target pod containers of cStor volume using CStorVolumePolicy resource. https://github.com/openebs/maya/pull/1565, https://github.com/openebs/cstor-csi/pull/66
  - Refactored the code to move the CVC operator from being embedded into maya-apiserver into its own deployment. https://github.com/openebs/maya/pull/1559
  - Add metrics support for cStor volume which can be pulled by Prometheus to show the metrics in k8s cluster. Available metrics are `Total capacity`, `Used capacity` and `Available capacity` in Bytes. https://github.com/openebs/cstor-csi/pull/64
  - Add raw block volume support for cStor volume to be attached as Raw Block Volume to pods. https://github.com/openebs/cstor-csi/pull/65
  - Enhance the validations on CSPC YAML using admission server. Some of the checks included are to catch errors like use of duplicate block devices, duplicate nodes, using a block device claimed by other CSPC/third party, providing a replacement block device with incorrect capacity and so forth. https://github.com/openebs/maya/pull/1543
  - Add support to add the following attributes to the cStor Pool Deployments specifying resource limits, pod priority class, tolerations. 
https://github.com/openebs/maya/pull/1567 https://github.com/openebs/maya/pull/1566 https://github.com/openebs/maya/pull/1549


### Enhancements

- [cStor] Add additional logs in the cStor pool management pods to capture the cases where pool import is stuck due to a slow or failed disk causing import command to hang. https://github.com/openebs/cstor/pull/281, https://github.com/openebs/maya/pull/1564

- [cStor, NDM ] Support an ENV variable ENABLE_COREDUMP= “1” that will control generation of core files for the cStor and NDM pods. By default, dumping cores will be disabled. https://github.com/openebs/cstor/pull/283, https://github.com/openebs/cstor/pull/282  https://github.com/openebs/node-disk-manager/pull/359 https://github.com/openebs/node-disk-manager/pull/358

- [cStor] Reduce the log flooding on cStor backup/restore controller by removing frequent logging during an update event. https://github.com/openebs/maya/pull/1563

- [upgrade] Improve the logs generated by upgrade jobs to include information about the pool and volume pool and volume status information. https://github.com/openebs/maya/pull/1556

- [upgrade] Remove the dependency on pod-exec into the jiva pods to check for upgrade status. The upgrade code will use the REST API exposed by jiva to check on the upgrade status. https://github.com/openebs/maya/pull/1572

### Major Bug Fixes
- [cStor] Fixes an issue where a cloned cStor Volume was always being mounted as ext4 filesystem, even when the source cStor volume was set to use non ext4 filesystem. https://github.com/openebs/external-storage/pull/104

- [Local PV] Fixes an issue which caused the cleanup pod for openebs-hostpath in Openshift / CoreOS cluster failed to get scheduled due to lack of less privileges granted to the helper pod. This fix will add openebs service account which has a privileged SCC to cleanup pod of local pv provisioner. https://github.com/openebs/maya/pull/1571

- [cStor] Fixes an issue in cstor-velero plugin where snapshot operations fail if the application uses a PVC using the older way of specifying the Storage Class via annotation. https://github.com/openebs/velero-plugin/pull/49

- [cStor] Fixed an issue causing the cStor target pod to restart due to cleaning up of mempool thread while destroying volume. https://github.com/openebs/istgt/pull/303

### E2E Testing Updates
- [New Test] Induce Jiva controller or replica failure when data sync is in progress on a newly added replica when used capacity is  more than 80%. https://github.com/mayadata-io/litmus/pull/120

- [New Test] Induce cStor controller failure when data sync is in progress on a newly added replica. https://github.com/mayadata-io/litmus/pull/118

- [New Test]Test case for resizing both ext4 and  XFS based volume using CSI. https://github.com/mayadata-io/litmus/pull/73

- [New Test]Implement chaos experiment for node failure and verify the volume's behaviour.https://github.com/mayadata-io/litmus/pull/103

- [New Test] Implement a Litmus  experiment for CSPC pool expansion [horizontal/vertical] [stripe,mirror,RAIDZ1,RAIDZ2] https://github.com/mayadata-io/litmus/pull/114

- [New Test] Implement test for replacing block device in a CSPC storage pool[stripe, mirror, RAIDZ1, RAIDZ2] https://github.com/mayadata-io/litmus/pull/107

- [New Test] Implement a test to validate if the volume is remounted automatically after recovering from RO state.  https://github.com/mayadata-io/litmus/pull/108

- [New Test] Implement a litmus experiment to induce the CRI failure mainly Docker, containerd  and cri-o and check the application data persistence running on Jiva PV. https://github.com/mayadata-io/litmus/pull/111

### E2E Platform Updates

Automated end-to-end tests are executed using the GitLab runner. The following platforms were verified. 

- Kubernetes 1.14, 1.15, 1.16 [[Test Runs](https://gitlab.openebs.ci/openebs/e2e-packet/pipelines/4399)]
- OpenShift 4.2 [[Test Runs](https://gitlab.openebs100.io/openebs/e2e-openshift/pipelines/4431)]
- Konvoy V1.2.3[[Test Runs](https://gitlab.openebs.ci/openebs/e2e-konvoy/pipelines/4425)]

### Backward Incompatibilities

For releases prior to 1.0, please refer to the respective release notes and upgrade steps.

* From 1.0.0: None.

* From 1.2:  If the status of CSP is either in `Init` or `PoolCreationFailed`, then `cstor-pool-mgmt` container in pool pod will attempt to create the pool. So, when there is a need to re-create pool for the same CSP due to ephemeral storage, CSP CR related to this pool needs to be edited to set `status.phase` as `Init`. As part of reconciliation, `cstor-pool-mgmt` container of pool pod will attempt to recreate the pool. Refer https://github.com/openebs/maya/pull/1401 for more details.

* From 1.3.0: None

* From 1.4.0: None

* From 1.5.0: Dumping cores has been disabled by default for cStor pool and NDM daemonset pods. This can be enabled by setting an ENV variable `ENABLE_COREDUMP` to `1`. The ENV setting can be added in cStor pool deployment for dumping core for cStor pool pod and the ENV setting can be added in ndm daemonset spec for dumping core for ndm daemonset pods.

**Note:** As part of OpenEBS upgrade or installation, `maya-apiserver` pod will restart if NDM blockdevice CRDs are not created before the creation of `maya-apiserver`. https://github.com/openebs/maya/pull/1381

### Install

#### Prerequisite to install
- Kubernetes 1.13+ is installed
- Make sure that you run the below installation steps with cluster admin context. The installation will involve creating a new Service Account and assigning to OpenEBS components.
- Make sure that [iSCSI Initiator](https://docs.openebs.io/docs/next/prerequisites.html) is installed on all the Kubernetes nodes.
- Node-Disk-Manager (NDM) helps in discovering the devices attached to Kubernetes nodes, which can be used to create storage pools. If you like to exclude some of the disks from getting discovered, update the filters in [NDM Config Map](https://docs.openebs.io/docs/next/ugndm.html) to exclude paths before installing OpenEBS.
- NDM runs as a privileged pod since it needs to access the device information. Please make the necessary changes to grant access to run in privileged mode. For example, when running in RHEL/CentOS, you may need to set the security context appropriately. Refer [Configuring OpenEBS with selinux=on](https://blog.openebs.io/configuring-openebs-to-run-with-security-enhanced-linux-1e5a90a91da2)

#### Install using kubectl
```
kubectl apply -f https://openebs.github.io/charts/openebs-operator-1.6.0.yaml
```
#### Install using helm stable charts
```
helm repo update
helm install --namespace openebs --name openebs stable/openebs --version 1.6.0
```

For more details refer to the documentation at: https://docs.openebs.io/



### Upgrade

The steps to upgrade are [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades). Kubernetes Job based upgrades to version 1.6 is supported only from 1.0 or 1.1 or 1.2 or 1.3 or 1.4 or 1.5 and follows a similar process like earlier releases.
- Upgrade OpenEBS Control Plane components.
- Upgrade Jiva PVs to 1.6, one at a time
- Upgrade CStor Pools to 1.6 and its associated Volumes, one at a time.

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

    kubectl delete crd castemplates.openebs.io
    kubectl delete crd cstorpools.openebs.io
    kubectl delete crd cstorvolumereplicas.openebs.io
    kubectl delete crd cstorvolumes.openebs.io
    kubectl delete crd cstorvolumereplicas.openebs.io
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

**Note:** As part of deleting the Jiva Volumes - OpenEBS launches scrub jobs for clearing data from the nodes. The completed jobs need to be cleared using the following command: 

    kubectl delete jobs -l openebs.io/cas-type=jiva -n <namespace>

### Limitations / Known Issues

For a more comprehensive list of open issues uncovered through e2e and community testing, please refer to GitHub [open issues](https://github.com/openebs/openebs/labels/release-note%2Fopen). Here is a quick summary of common known issues. 

- The current version of OpenEBS cStor is not optimized for performance-sensitive applications.

- LocalPV RawBlock volumes are not supported when the application container is running in privileged mode.
Upgrade of alpha features like cStor Pools using new schema (CSPC), cStor CSI Driver, Jiva CSI Driver, MayaStor and ZFS Local PV are not supported.

- A healthy volume(cStor or Jiva) which has a slow replica  due to disk slowness or has huge network latency can cause volume read-only. In this case, a write IO to that slow replica takes more than 15-30 seconds to communicate with its controller which might cause disconnection from the initiator.

- Over provisioning is enabled by default on cStor volumes. In case of application such as ElasticSearch, Postgresql  which uses `ext4` filesystem without unmap support and when a data is written and modified, `ext4` tends to use new blocks of storage without sending any delete (unmap) requests back to the underlying block storage - like cStor. This can be avoided by setting a configuration on storage class based on resource quota to set a limit on the sum of capacity allocated to all the PVCs to be within the available capacity of the underlying cStor Pools. Further details are tracked [here](https://github.com/openebs/openebs/issues/2855).

- cStor volume will be offline when ReplicationFactor is not greater than 50% and then cStor volume will not come online automatically and then reconstructing data to recovered replicas. It requires manual steps to make the volume online and reconstruct the data to the replaced replicas from a healthy replica once the cStor volume is online.

- If a pending PVC related to openebs-device StorageClass is deleted, there are chances of getting stale BDCs which ends up in consuming BDs. You have to manually delete the BDC to reclaim it.

- In OpenShift 3.10 or above, NDM daemon set pods and NDM operators will not be upgraded if NDM daemon set's DESIRED count is not equal to the CURRENT count. This may happen if `nodeSelectors` have been used to deploy OpenEBS related pods OR if master/other nodes have been tainted in the k8s cluster.

- Jiva Controller and Replica pods are stuck in Terminating state when any instability with the node or network happens and the only way to remove those containers is by using docker rm -f on the node. https://github.com/openebs/openebs/issues/2675

- cStor Target or Pool pods can at times be stuck in a Terminating state. They will need to be manually cleaned up using kubectl delete with 0 sec grace period. Example: kubectl delete deploy -n openebs --force --grace-period=0

- cStor pool pods can consume more memory when there is continuous load. This can cross the memory limit and cause pod evictions. It is recommended that you create cStor pools by setting the Memory limits and requests.

- Jiva Volumes are not recommended if your use case requires snapshots and clone capabilities.

- Jiva Replicas use a sparse file to store the data. When the application causes too many fragments (extents) to be created on the sparse file, the replica restart can cause replica to take longer time to get attached to the target. This issue was seen when there were 31K fragments created.

- Volume Snapshots are dependent on the functionality provided by Kubernetes. The support is currently alpha. The only operations supported are:
   - Create Snapshot, Delete Snapshot and Clone from a Snapshot. Creation of the Snapshot uses a reconciliation loop, which would mean that a Create Snapshot operation will be retried on failure until the Snapshot has been successfully created. This may not be a desirable option in cases where Point in Time snapshots are expected.

- If you are using K8s version earlier than 1.12, in certain cases, it will be observed that when the node hosting the target pod is offline, the target pod can take more than 120 seconds to get rescheduled. This is because target pods are configured with Tolerations based on the Node Condition, and TaintNodesByCondition is available only from K8s 1.12. If running an earlier version, you may have to enable the alpha gate for TaintNodesByCondition. If there is an active load on the volume when the target pod goes offline, the volume will be marked as read-only.

- If you are using K8s version 1.13 or later, that includes the checks on ephemeral storage limits on the Pods, there is a chance that OpenEBS cStor and Jiva pods can get evicted - because there are no ephemeral requests specified. To avoid this issue, you can specify the ephemeral storage requests in the storage class or storage pool claim. (https://github.com/openebs/openebs/issues/2294)

- When the disks used by a cStor Pool are detached and reattached, the cStor Pool may miss detecting this event in certain scenarios. Manual intervention may be required to bring the cStor Pool online. (https://github.com/openebs/openebs/issues/2363)

- When the underlying disks used by cStor or Jiva volumes are under disk pressure due to heavy IO load, and if the Replicas take longer than 60 seconds to process the IO, the Volumes will get into Read-Only state. In 0.8.1, logs have been added to the cStor and Jiva replicas to indicate if IO has longer latency. (https://github.com/openebs/openebs/issues/2337)

- LocalPV RawBlock volumes are not supported when the application container is running in privileged mode.

- Upgrade of alpha features like cStor Pools using new schema (CSPC), cStor CSI Driver, MayaStor and ZFS Local PV are not supported.

- An application may go into read-only state during Jiva upgrade if multipath support is enabled on the Nodes. It requires manual relogin of iscsi on the node where application pod is running or scheduling of the application onto another node to make the application into running state.

### Support

- [Slack community](https://openebs.org/community)
  - Already signed up? Head to our discussions at [#openebs-users](https://openebs-community.slack.com/messages/openebs-users/)
- Raise an [issue](https://github.com/openebs/openebs/issues)
