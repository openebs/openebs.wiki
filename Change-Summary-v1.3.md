## Status: Completed ( 15-October-2019 )

### New Capabilities

In this release, the following progress was made on several new capabilities in terms of feasibility assessment and working on the design notes. Some of the capabilities being worked on include:

- Support for a new Local PV type created on top of ZFS pools available on the node. For more information refer to: https://github.com/openebs/zfs-localpv

- Support for an initial version of NDM prometheus metrics exporter. The design details are available under: https://github.com/openebs/openebs/pull/2733

- Support for Auto Scaling of cStor Pools. https://github.com/openebs/openebs/pull/2798

- Support for enabling CSI driver for Jiva volumes. The design document is currently in [Google docs](https://docs.google.com/document/d/1CfL4_JL60aAOKZeFy9LsAWPmyPngGelA1vu4xHHe8XI/edit?disco=AAAAD2x4t8I&ts=5da57fe7&usp_dm=true).

### Enhancements

- Enhanced the cStor Pool Management capabilities to support adding a new replica, moving a replica to a new pool. This feature is currently in alpha version. This feature helps with cases where the node where cStor replica has been taken out of the cluster or has gone into an unrecoverable state. This feature is also the building block for adding cluster auto scaling support for cStor Data Engine. For more details refer to the [Design Notes on cStor Replica Scaleup](https://github.com/openebs/openebs/blob/master/contribute/design/1.x/replica_scaleup/dataplane/20190910-replica-scaleup.md). https://github.com/openebs/maya/pull/1457, https://github.com/openebs/istgt/pull/278, https://github.com/openebs/cstor/pull/270, https://github.com/openebs/maya/pull/1447

- Enhanced and refactored the build scripts to allow creation of ARM based container images for for NDM, Jiva, OpenEBS API Server and OpenEBS Local PV Dynamic Provisioner. https://github.com/openebs/node-disk-manager/pull/308, https://github.com/openebs/node-disk-manager/pull/326, https://github.com/openebs/external-storage/pull/101, https://github.com/openebs/maya/pull/1477, https://github.com/openebs/jiva/pull/244, https://github.com/openebs/jiva/pull/251

- Enhanced the new CSPC Schema and Operator to allow users to specify Resource Requests and Limits on the cStor Pods. `resource` field on CSPC is used to pass resource limit and requests to `cstor-pool` container and `auxResource` field on CSPC is used to pass `resource limit` and `requests` to other 2 containers such as `cstor-mgmt` and `m-exporter`. https://github.com/openebs/maya/pull/1444

- Enhanced the CSI Driver for cStor to handle scenarios where there can be multiple cstor operator or maya-apiserver are active in a cluster. Added a mechanism to use the Kubernetes Lease API to elect a leader among the multiple instances in the cluster. Also enhanced the CSI Driver for cStor to record failure events on the cStor Volume Claim custom resource.  https://github.com/openebs/maya/pull/1450, https://github.com/openebs/maya/pull/1456



### Major Bug Fixes

- Fixed an issue where backups on cStor Volumes via `openebs-velero` plugin failed, due a CVR getting into unhealthy state after scheduling a backup. A new check has been added to assert that CVR is healthy before proceeding with the backup, along with asserting during initial backup request creation. https://github.com/openebs/velero-plugin/pull/42

- Fixed an issue where OpenEBS cstor and jiva volumes failed to provision on Kubernetes 1.16 due to the deprecated API versions in favor of newer and more stable API versions. https://github.com/openebs/maya/pull/1455

- Fixed a bug where cStor volume becoming read-only due to restart of `cstor-volume-mgmt` container alone in the target pod. https://github.com/openebs/istgt/pull/284

- Fixed the wrong status on CVR from Duplicate to Online. Duplicate state on CVR was blocking reconcile on the volume creation in ephemeral case. https://github.com/openebs/maya/pull/1449

- Fixed a bug in cStor storage pool YAML. The livenessProbe command  `zfs set io.openebs:livenesstimestamp`  sets the value of io.openebs:livenesstimestamp to the current timestamp. In previous versions, this value was not set properly because of some shell quoting issues in the command. https://github.com/openebs/maya/pull/1461

- Fixed a bug where Jiva volume running on CentOS 7 / RHEL in OpenShift cluster is going to read-only when the controller pod is restarted either due to node restart or upgrades or any other reason. This is due to iSCSI default timeout is replaced with 5 sec if multipath support is enabled on the node. https://github.com/openebs/jiva/pull/245, https://github.com/openebs/gotgt/pull/26, https://github.com/openebs/gotgt/pull/24

### Backward Incompatibilities

For releases prior to 1.0, please refer to the respective release notes and upgrade steps.

From 1.0.0: None. 

From 1.1.0: None.

From 1.2, if the status of CSP is either in `Init` or `PoolCreationFailed`, `cstor-pool-mgmt` container in pool pod will attempt to create the pool. So, when there is a need to re-create pool for the same CSP due to ephemeral storage, CSP CR related to this pool needs to be edited to set `status.phase` as `Init`. As part of reconciliation, `cstor-pool-mgmt` container of pool pod will attempt to recreate the pool. Refer https://github.com/openebs/maya/pull/1401 for more details.

**Note:** As part of OpenEBS upgrade or installation, `maya-apiserver` pod will restart if NDM blockdevice CRDs are not created before the creation of maya-apiserver. https://github.com/openebs/maya/pull/1381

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

- Upgrade of CSPC pools and volumes from OpenEBS version 1.2 to 1.3 is not supported.

- To provision cStor volume using CSI provisioner, use volume capacity in `Gi` or `Ti`. Else, volume capacity would be less than the desired size due to G to Gi conversion.

- Application may go into read-only state during Jiva upgrade if multipath support is enabled on the Nodes. It requires manual relogin of iscsi on the node where application pod is running or scheduling of the application onto another node to make the application into running state.

- The current version of OpenEBS volumes are not optimized for performance-sensitive applications.

- cStor volume will be offline when `ReplicationFactor` is not greater than 50% and then cStor volume will not come online automatically and then reconstructing data to recovered replicas. It requires manual steps to make the volume online and reconstruct the data to the replaced replicas from a healthy replica once the cStor volume is online.

- If a pending PVC related to `openebs-device` StorageClass is deleted, there are chances of getting stale BDCs which ends up in consuming BDs. You have to manually delete the BDC to reclaim it.

- In OpenShift 3.10 or above, NDM daemon set pods and NDM operators will not be upgraded if NDM daemon set's DESIRED count is not equal to the CURRENT count. This may happen if nodeSelectors have been used to deploy OpenEBS related pods OR if master/other nodes have been tainted in the k8s cluster.

- Jiva Controller and Replica pods are stuck in `Terminating` state when any instability with the node or network happens and the only way to remove those containers is by using `docker rm -f` on the node. https://github.com/openebs/openebs/issues/2675

- cStor Target or Pool pods can at times be stuck in a `Terminating` state. They will need to be manually cleaned up using kubectl delete with 0 sec grace period. 
  Example: `kubectl delete deploy -n openebs --force --grace-period=0`

- cStor pool pods can consume more memory when there is continuous load. This can cross the memory limit and cause pod evictions. It is recommended that you create cStor pools by setting the Memory limits and requests.

- Jiva Volumes are not recommended if your use case requires snapshots and clone capabilities.

- Jiva Replicas use sparse file to store the data. When the application causes too many fragments (extents) to be created on the sparse file, the replica restart can cause replica to take longer time to get attached to the target. This issue was seen when there were 31K fragments created.

- Volume Snapshots are dependent on the functionality provided by Kubernetes. The support is currently alpha. The only operations supported are:
  - Create Snapshot, Delete Snapshot and Clone from a Snapshot. Creation of the Snapshot uses a reconciliation loop, which would mean that a Create Snapshot operation will be retried on failure until the Snapshot has been successfully created. This may not be a desirable option in cases where Point in Time snapshots are expected.

- If you are using K8s version earlier than 1.12, in certain cases, it will be observed that when the node hosting the target pod is offline, the target pod can take more than 120 seconds to get rescheduled. This is because target pods are configured with Tolerations based on the Node Condition, and TaintNodesByCondition is available only from K8s 1.12. If running an earlier version, you may have to enable the alpha gate for TaintNodesByCondition. If there is an active load on the volume when the target pod goes offline, the volume will be marked as read-only.

- If you are using K8s version 1.13 or later, that includes the checks on ephemeral storage limits on the Pods, there is a chance that OpenEBS cStor and Jiva pods can get evicted - because there are no ephemeral requests specified. To avoid this issue, you can specify the ephemeral storage requests in the storage class or storage pool claim. (https://github.com/openebs/openebs/issues/2294)

- When the disks used by a cStor Pool are detached and reattached, the cStor Pool may miss detecting this event in certain scenarios. Manual intervention may be required to bring the cStor Pool online. (https://github.com/openebs/openebs/issues/2363)

- When the underlying disks used by cStor or Jiva volumes are under disk pressure due to heavy IO load, and if the Replicas take longer than 60 seconds to process the IO, the Volumes will get into Read-Only state. In 0.8.1, logs have been added to the cStor and Jiva replicas to indicate if IO has longer latency. (https://github.com/openebs/openebs/issues/2337) 