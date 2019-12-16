## Status: Completed on 14-December-2019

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

- [Jiva and Local PV] Fixes a vulnerability reported with the default helper pod images - `openebs/openebs-tools` and `openebs/linux-utils`, which were derived from alpine 3.8. Fixed by upgrading the helper pod image to latest tag with the security vulnerability fixes. Helper pods are used to run tasks like cleaning up of Jiva files after Jiva PV is deleted, create or remove host path directories for hostpath Local PV, scrub the block devices after they have been released by NDM etc. This change also ensures the same `linux-utils` image is used across all the components of openebs. Users can always override this default image by passing in their custom image via the ENV/helm values or StorageClass annotations. A new repository called `openebs/linux-utils` is created to build the latest image as part of the release process. 
https://github.com/openebs/node-disk-manager/pull/351, https://github.com/openebs/maya/pull/1538

### Breaking Changes

- Local PV (hostpath) and NDM were using a helper pod to perform PV cleanup operations. This operation was performed by launching a helper pod. The image used by Local PV and NDM were `openebs/openebs-tools` and `openebs/linux-utils`. With this release, a single image (`openebs/linux-utils`) will be used by Local PV and NDM. And the same image will also be used for Jiva to cleanup PV. If you are using a customized openebs installation, you will have to update your openebs-operator.yaml or helm values accordingly. Please refer to the following commits:
  - [changes to openebs-operator.yaml](https://github.com/openebs/charts/commit/4bd65fd4b3b1b46caddcf736f64a2d47faef20b4#diff-80a5f409d84505c2bdda5c903d1858f2)
  - [changes to helm values](https://github.com/helm/charts/commit/d8b5b627c7b0eeee5b3f8cf368b7e50ffb86f382#diff-a049be51b68c82691da45446acbbce87)


### New Capabilities

- [cStor] Add support for building cStor on ARM builds. 
  https://github.com/openebs/libcstor/pull/35, https://github.com/openebs/cstor/pull/278, 
  https://github.com/openebs/cstor/pull/279, https://github.com/openebs/istgt/pull/293, 
  https://github.com/openebs/istgt/pull/294, https://github.com/openebs/istgt/pull/292

- [Local PV with device] Add an option to request for OpenEBS Local PV with block device to be attached as Raw Block Volume to pods. https://github.com/openebs/maya/pull/1536


### Alpha Feature Updates

- [ZFS Local PV] Add support for applications to provision a `zfs` file system directly in the ZFS POOL storage. The earlier options of adding ext2, ext3, ext4 and xfs filesystem on top of the ZFS zVol are also supported. https://github.com/openebs/zfs-localpv/pull/15
 
- [ZFS Local PV] Setup Travis to run basic integration tests. https://github.com/openebs/zfs-localpv/pull/21
 
- [cStor CSI Driver] Add support for `xfs` filesystem to provision `xfs` based cStor CSI volume. The addition of support will install `xfsprogs` inside the container running CSI plugin services.  Default `fsType` is `ext4` and adding `fsType ` as `xfs` in storage class parameters will create XFS based volume. https://github.com/openebs/cstor-csi/pull/57
 
- [cStor Pools new Schema] Support for replacing a block device used by cStor Pool by modifying the CSPC custom resource. The user request/intent will be picked up by the new CSPC operator and disk replacement operation will be carried out. This is useful in cases where cStor Pools are deployed in on-prem setups and the devices used are about to fail or have failed. 
  
  The new version of cStor Schema has been introduced to address the user feedback in terms of ease of use for cStor provisioning as well as to make it easier to perform Day 2 Operations on cStor Pools using GitOps. Note that existing StoragePoolClaim pools will continue to function as-is. Along with stabilizing the new schema, we have also started working on migration feature - which will easily migrate the clusters to new schema in the upcoming releases.
Note: We recommend users to try out the new schema on greenfield clusters to provide feedback. Get started with these [instructions](https://blog.mayadata.io/openebs/cstor-pool-operations-via-cspc-in-openebs). 

  The design for this feature is available here. https://github.com/openebs/maya/pull/1540, https://github.com/openebs/maya/pull/1541, https://github.com/openebs/maya/pull/1539
 
- [cStor CSI Driver] Auto-remount feature has been added for cStor volumes with ext4 filesystem. Volumes formatted with ext4 and backed by iSCSI can get into read-only mode due to network outages or IO errors. The CSI Driver will automatically remount to `RW` once the volume becomes accessible. This feature is still in the experimental phase and is disabled by default. `REMOUNT` environmental variable can be added to CSI node section in `cstor- csi-operator` to enable the same as shown below:
 
  ```
  kind: DaemonSet
  metadata:
    name: openebs-cstor-csi-node
  spec:
    template:
      spec:
        containers:
          - name: openebs-csi-plugin
            env:
              - name: REMOUNT
                value: "true"
  ```
  https://github.com/openebs/cstor-csi/pull/56

- [cStor CSI Driver] Fixes an issue in cStor CSI volume capacity conversion that was rounding of the bytes and provisioning a lower capacity volume than what was requested by a user. To provision cStor volume using CSI provisioner, use volume capacity in Gi, Ti etc. as a best practice. If volume size is specified in G, T etc, then volume capacity would be less than the desired size due to G to Gi conversion. https://github.com/openebs/cstor-csi/pull/59
 
- [Jiva CSI Driver] A new project has been started to implement the CSI driver for the Jiva Volumes. In addition to supporting the CSI Driver, a new Jiva operator is also being implemented to help with auto-scaling up and down of replicas. https://github.com/openebs/jiva-csi https://github.com/openebs/jiva-operator

### Enhancements

- [NDM] Enhance the NDM block discovery module to log block device hierarchy information like `Parent`,`Partitions`, `Holders` and `Slaves` obtained by parsing the `sysfs`. The information will be logged during the initial udev scan performed as part of NDM daemon pod initialization. This will allow to troubleshoot issues like missing block devices by looking into the logs, instead of having to run `lsblk` commands from within the pod.
https://github.com/openebs/node-disk-manager/pull/353, https://github.com/openebs/node-disk-manager/pull/331
 
- [Jiva] Refactor the Jiva Target to use the latest changes from gostor/gotgt, as well as refactor the code to directly use the upstream gostor/gotgt. The changes made to forked repo openebs/gotgt have all been upstreamed. 
https://github.com/openebs/jiva/pull/258 
 
- [cStor] Avoid cStor pools from getting evicted as part of the cluster auto-scale down. This is achieved by adding the following annotation `cluster-autoscaler.kubernetes.io/safe-to-evict": "false"` to the cStor pool pods. https://github.com/openebs/maya/pull/1481, https://github.com/openebs/maya/pull/1546
 
- [General] Improved the log and error messages in the OpenEBS Upgrade module. Enables the users to troubleshoot issues where upgrade jobs might be waiting on some pre-flight checks to be satisfied prior to execute the upgrade. In the previous release, there was no indication of what the upgrade job was waiting on. https://github.com/openebs/maya/pull/1533

### Major Bug Fixes

- [cStor] Fixes a bug where cStor Volume Replica failed to initialize if there were any failures during the initial attempt to create the cStor Volume Replica. https://github.com/openebs/maya/pull/1525
 
- [cStor] Fixes an issue with liveness probe on cStor Pool pods that failed to determine if the cStor Pool was unhealthy due to loss of underlying devices. The liveness probe command would hang and kubelet can’t determine if the command failed. The fix is to set a timeout on the command executed and return non-zero exit code if command exceeds the timeout. The default timeout is set at 120 seconds. https://github.com/openebs/maya/pull/1544
 
- [Local PV] Fixes a bug where helper pods launched by local-pv provisioner fails to run. The fix is by adding openebs service account to the pods launched by local-pv provisioner. This is mainly needed in Openshift / CoreOS clusters where the pods need to be in a privileged security context and should use the openebs service account which has a privileged SCC in OpenShift. https://github.com/openebs/maya/pull/1542

- [Upgrade] Fixes a bug where upgrade jobs failed to determine the correct container name to be upgraded when the images are hosted in a custom server with customer port like `ourserver:port/openebs/theimagename:thetag`. The upgrade job was considering the text after the first `:` to be a tag. This was changed to use the text after the last `:`. https://github.com/openebs/maya/pull/1557

### E2E Testing Updates

- [New Test] Verify that Backup and Restore using Velero works for applications running on storage engines such as cStor, Jiva and Local PV. This test uses a custom application that writes data into the volume and verification involves checking that data is intact upon restore. 

- [New Test] Verify that NFS provisioner can be used with cStor and Jiva volumes. This test involves verifying that Wordpress Pod with RWM PVC is up and running with NFS backed OpenEBS volume. 

- [New Test] Verify the resiliency of RWM volumes provisioned on OpenEBS  cStor and Jiva using the following Chaos Tests. The test includes verifying that data from multiple pods writing to a RWM volume is accessible after the execution of below chaos tests. 
    - Killing applications running on NFS volume on cStor and Jiva.
    - Killing cStor Target pod containers such as `istgt` and `volume-mgmt` corresponding to the volume mounted on NFS provisioner and validate the applications.
    - Failing the cStor target pod corresponding to the volume mounted on NFS provisioner.
    - Killing Jiva Controller pod containers corresponding to the volume mounted on NFS provisioner and validate the applications mounted with RWM volumes.
    - Jiva controller failure where NFS provisioner uses the corresponding Jiva volume.
- [New Test]  Added E2E tests validating cStor volume replica scale up and scale down functionality.
- [New Test] Validate the functionality added for the cStor CSI Driver. 
    - Validating if cStor volume mounted as `ext4` file system can be resized successfully.
    - Validating if snapshot and clone can be created on cStor volume successfully.


### E2E Platform Updates

Automated end-to-end tests are executed using the GitLab runner. The following platforms were verified. 

- Kubernetes 1.14, 1.15, 1.16 [[Test Runs](https://gitlab.openebs.ci/openebs/e2e-packet/pipelines/4399)]
- OpenShift 4.2 [[Test Runs](https://gitlab.openebs100.io/openebs/e2e-openshift/pipelines/4431)]
- Konvoy V1.2.3[[Test Runs](https://gitlab.openebs.ci/openebs/e2e-konvoy/pipelines/4425)]

### Backward Incompatibilities

For releases prior to 1.0, please refer to the respective release notes and upgrade steps.

From 1.0.0: None.

From 1.2:  If the status of CSP is either in `Init` or `PoolCreationFailed`, then `cstor-pool-mgmt` container in pool pod will attempt to create the pool. So, when there is a need to re-create pool for the same CSP due to ephemeral storage, CSP CR related to this pool needs to be edited to set `status.phase` as `Init`. As part of reconciliation, `cstor-pool-mgmt` container of pool pod will attempt to recreate the pool. Refer https://github.com/openebs/maya/pull/1401 for more details.

From 1.3.0: None

From 1.4.0: None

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
kubectl apply -f https://openebs.github.io/charts/openebs-operator-1.5.0.yaml
```
#### Install using helm stable charts
```
helm repo update
helm install --namespace openebs --name openebs stable/openebs --version 1.5.0
```

For more details refer to the documentation at: https://docs.openebs.io/



### Upgrade

The steps to upgrade are [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades). Kubernetes Job based upgrades to version 1.5 is supported only from 1.0 or 1.1 or 1.2 or 1.3 or 1.4 and follows a similar process like earlier releases.
- Upgrade OpenEBS Control Plane components.
- Upgrade Jiva PVs to 1.5, one at a time
- Upgrade CStor Pools to 1.5 and its associated Volumes, one at a time.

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

If you are having issues in setting up or upgrade, you can contact us via:
- Slack community
Already signed up? Head to our discussions at #openebs-users
- Raise an issue
