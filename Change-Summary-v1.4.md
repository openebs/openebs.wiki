## Status: Completed on 15-November-2019

### Security Vulnerabilities Fixed
- When OpenEBS was installed using the operator YAML using kubectl, the default user account was granted the same privileges like the maya-operator service account. With this release the operator YAML as been fixed to not grant any additional privileges to default user account. https://github.com/openebs/openebs/pull/2816

### New Capabilities

- cStor CSI Driver (Alpha) added support for snapshot and clone functionality. cStor CSI Driver works with cStor Volumes created using the new cStor Schema introduced in the previous releases. https://github.com/openebs/maya/pull/1505. For using this alpha functionality please refer to the following: https://github.com/openebs/cstor-csi/blob/master/README.md#clone-a-cstor-volume-using-openebs-csi-driver

- Local PV over ZFS (Alpha) has added the following additional functionality. 
  - Support of encryption feature in Local PV created on a  ZFS based storage pool. This can be achieved by mentioning `encryption` parameter in corresponding StorageClass. Also, ZFS driver will now inherit properties from the corresponding ZFS storage pool if they are not provided in the storage class. For more information refer to: https://github.com/openebs/zfs-localpv/pull/6
  
  - Support for adding topology information for Local PV on ZFS based storage pool. The details of appropriate ZFS storage pool can be mentioned in the corresponding StorageClass via topology so that the scheduler will take care of scheduling the application on the appropriate node. For more information refer to: https://github.com/openebs/zfs-localpv/pull/7

  - Support for scheduling Local PV on appropriate ZFS storage pool on a node which has less number of Local PV volume provisioned in the given pool. https://github.com/openebs/zfs-localpv/pull/8

  - Support of the XFS file system for Local PV creation on ZFS based storage pools. https://github.com/openebs/zfs-localpv/pull/10 

- Support an alpha feature in NDM to add Prometheus exporter for exposing disk-level metrics. This Cluster level exporter gives details of blockdevice such as state, claim state etc. The metrics are exposed by default via 9100 port at `/metrics` endpoint of the new exporter deployment. For more information refer to: https://github.com/openebs/node-disk-manager/pull/305

- Support of setup arm builds for `openebs-apiserver` and `local provisioner`. The images will be built on top of `arm64v8/ubuntu:18.04`. https://github.com/openebs/maya/pull/1477

### Enhancements

- Enhanced the OpenEBS Admission Server that validates the PVC requests to automatically generate required TLS resources using the Kubernetes Certificate API. This eliminates the need for specifying the TLS keys in the install YAML. https://github.com/openebs/maya/pull/1500, https://github.com/openebs/maya/pull/1507, https://github.com/openebs/maya/pull/1511

- Enhanced the cStor Data Engine to support scale up and scale down of the number of volume replicas by modifying the cStor Volume CR. The current version supports scaling down of the replica one at a time when the volume is healthy. https://github.com/openebs/istgt/pull/289, https://github.com/openebs/maya/pull/1499

- Enhanced cStor Volume CR to include information about known replicas as well as currently connected replicas. https://github.com/openebs/maya/pull/1496

- Enhanced cStor Volume Replica CR status field with two additional phases called `NewReplicaDegraded ` and `ReconstructingNewReplica `. `NewReplicaDegraded` means cStor volume replica is newly created and it is successfully connected with its target pod. `ReconstructingNewReplica` means cStor volume replica is newly created and it started reconstructing entire data from another healthy replica. https://github.com/openebs/maya/pull/1514

### Major Bug Fixes

- Fixes a bug in Jiva where Jiva replica pods are stuck in `crashedloopbackoff` state after a restart. This happens due to a case where `tmp` file created for verifying extent mapping support was not deleted due to some errors and the file was not again opening for further operations due to which file reference was nil and it was giving "invalid argument" error. https://github.com/openebs/jiva/pull/255

- Fixes a bug in cStor target that could cause a data loss scenario in case the user has scaled up the number of volume replicas from 1 to 3. The issue can occur in a case where target is restarted prior to the new replicas completed their initialization process and after restart the two new replicas get connected prior to the healthy replica. This fix adds checks to determine that non healthy replicas don't take precedence over the healthy replica during replica scale up scenario. https://github.com/openebs/libcstor/pull/34, https://github.com/openebs/cstor/pull/275 

- Fixes a bug in NDM for device detection in KVM-based virtual machines. A new disk model `QEMU_HARDDISK` is added to the list of disk models. https://github.com/footplus  https://github.com/openebs/node-disk-manager/pull/333

- Fixes a bug in NDM, where the os-disk filter was not able to exclude the blockdevices if the OS  was installed on an NVMe device. https://github.com/openebs/node-disk-manager/pull/328


### E2E Testing Updates

- Validated latest version of OpenEBS in E2E pipeline against Kubernetes versions v1.16.1, v1.15.2,  v1.15.0, v1.14.5, v1.13.5.

- Implemented node failure scenario for Jiva and cStor volumes for handling `multi-attach error`. To mitigate the multi-attach error,  following the workaround by deleting the node CR.

- Added e2e tests using Litmus experiments for cStor backup and restore operations.

- Added e2e tests using Litmus experiment to scale up the replicas of cStor volume.

- Added e2e tests using Litmus experiment to migrate cStor volume replica from one cStor pool to another.

- Added e2e tests using Litmus experiments to replace cStor volume replica into another pool by failing a node when there is any network/hardware related problems happened on the particular node.

### Backward Incompatibilities

For releases prior to 1.0, please refer to the respective release notes and upgrade steps.

From 1.0.0: None.

From 1.2:  If the status of CSP is either in `Init` or `PoolCreationFailed`, then `cstor-pool-mgmt` container in pool pod will attempt to create the pool. So, when there is a need to re-create pool for the same CSP due to ephemeral storage, CSP CR related to this pool needs to be edited to set `status.phase` as `Init`. As part of reconciliation, `cstor-pool-mgmt` container of pool pod will attempt to recreate the pool. Refer https://github.com/openebs/maya/pull/1401 for more details.

From 1.3.0: None

**Note:** As part of OpenEBS upgrade or installation, `maya-apiserver` pod will restart if NDM blockdevice CRDs are not created before the creation of `maya-apiserver`. https://github.com/openebs/maya/pull/1381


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

- Upgrade of alpha features like cStor Pools using new schema (CSPC), cStor CSI Driver, MayaStor and ZFS Local PV are supported.

- To provision cStor volume using CSI provisioner, use volume capacity in `Gi`, `Ti` etc. Else, volume capacity would be less than the desired size due to `G` to `Gi` conversion.

- Application may go into read-only state during Jiva upgrade if multipath support is enabled on the Nodes. It requires manual relogin of iscsi on the node where application pod is running or scheduling of the application onto another node to make the application into running state.

- The current version of OpenEBS cStor is not optimized for performance-sensitive applications.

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

