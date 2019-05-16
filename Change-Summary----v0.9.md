## Status : In Progress

### New Capabilities and Enhancements

New Capabilities and Enhancements
* Support for Dynamic Provisioning of Local PV (https://github.com/openebs/maya/pull/1172). OpenEBS is now bundled with a Local PV Dynamic Provisioner that can be used to create Local PVs using a hostpath. By default the hostpath is configured as `/var/openebs/local`, which can either be changed during install by passing in the `OPENEBS_IO_BASE_PATH` ENV parameter to the Local PV dynamic provisioner or via the StorageClass as follows:
  ```
  ---
  apiVersion: storage.k8s.io/v1
  kind: StorageClass
  metadata:
    name: openebs-hostpath
    annotations:
      openebs.io/cas-type: local
      cas.openebs.io/config: |
        # (Default)
        - name: BasePath
          value: "/var/openebs/local"
  provisioner: openebs.io/local
  volumeBindingMode: WaitForFirstConsumer
  reclaimPolicy: Delete
  ---
  ```
  This feature builds on top of the Local PV volumes already supported in Kubernetes and marked as GA with Kubernetes 1.14. Local PVs are useful when running Statefulsets that can taken care of the replication and data protection and only require higher performance from the underlying storage - close to what is served by raw IOs on the disk. 

  OpenEBS Local PV dynamic provisioner is introduced as a beta feature in the current release and work is underway to integrate this feature with the Device Management capabilities of OpenEBS Node (Storage) Device Manager.

  Note that to use OpenEBS Local PV, you need to Kubernetes 1.12 or higher. 

* Enhanced the cStor Volumes to support Backup/Restore to S3 compatible storage using the incremental snapshots supported by cStor Volumes.  https://github.com/openebs/maya/pull/1136. This feature is implemented by integrating into Heptio Velero - Backup/Restore Plugins. Refer OpenEBS Velero Plugin docs for further instructions on using this feature. 

* Enhanced the cStor Volume Replica to support an anti-affinity feature that works across PVs. (https://github.com/openebs/maya/pull/950). For example, when using cStor Volumes in a Statefulset, each Volume can be configured with a single Replica. Using this anti-affinity feature, user can achieve high availability by making sure the cStor Replica of each PV are scheduled on different cStor Pool/Node. This feature can be enabled by using the PVC labels. In a Statefulset, the feature can be enabled as follows:
  ```
  < < snipped > >
  apiVersion: apps/v1
  kind: StatefulSet
  metadata:
    name: busybox1
    labels:
      app: busybox1
  spec:
    serviceName: busybox1
    replicas: 1
    selector:
      matchLabels:
        app: busybox1
        openebs.io/replica-anti-affinity: busybox1
    template:
      metadata:
        labels:
          app: busybox1
          openebs.io/replica-anti-affinity: busybox1
  < < snipped > >
  ```

* Enhanced the cStor Volume to support scheduling the cStor Volume Targets along side the application pods that interacts with the cStor Volume. https://github.com/openebs/maya/pull/966. Using this feature, user can decide to co-locate the cStor Volume - target pod with the application pod. Based on the application name provided to `openebs.io/sts-target-affinity`, the provisioner will attach a Pod Affinity setting to the cStor Target Pod. This feature requires that the user specify the application name in the statefulset pod labels. 
  ```
  < < snipped > >
  apiVersion: apps/v1
  kind: StatefulSet
  metadata:
    name: test-application
    labels:
      app: test-application
  spec:
    serviceName: test-application
    replicas: 1
    selector:
      matchLabels:
        app: test-application
        openebs.io/sts-target-affinity: test-application
    template:
      metadata:
        labels:
          app: test-application
          openebs.io/sts-target-affinity: test-application
  < < snipped > >
  ```
* Enhances the Jiva Volume provisioning to provide an option called DeployInOpenEBSNamesace. (https://github.com/openebs/maya/pull/1183). DeployInOpenEBSNamesace policy can be used to instruct the OpenEBS Jiva Volume Pods to be deployed in the OpenEBS Namespace instead of deploying them in the PVC Namespace. Example:
  ```
  ---
  apiVersion: storage.k8s.io/v1
  kind: StorageClass
  metadata:
    name: jiva-pods-in-openebs-ns
    annotations:
      openebs.io/cas-type: jiva
      cas.openebs.io/config: |
        - name: DeployInOpenEBSNamespace
          enabled: "true"
  provisioner: openebs.io/provisioner-iscsi
  ---
  ```

* Enhanced the cStor Volume Provisioning to be customized for varying workload or platform type (https://github.com/openebs/maya/pull/968). The number of threads created for processing the IO from a cStor volume can be controlled using the following parameters:
  Luworkers (LUN Workers) specifies the number of threads to be created at the cStor Target. (Default is 6)
  ZvolWorkers specifies the number of threads to be allocated for each of the cStor Volume Replica. (Default is equal to the number of cores)
  QueueDepth specifies the number of parallel IOs that a client can perform on a cStor Volume (Default is 32). 
  The configuration options can be provided as Storage Policies in the StorageClass as shown below:
  ```
  apiVersion: storage.k8s.io/v1
  kind: StorageClass
  metadata:
    name: openebs-cstor-custom
    annotations:
      openebs.io/cas-type: cstor
      cas.openebs.io/config: |
        - name: StoragePoolClaim
          value: "sparse-claim-auto"
        - name: QueueDepth
          value: "20"
        - name: Luworkers
          value: "10"
        - name: ZvolWorkers
          value: "4"
  provisioner: openebs.io/provisioner-iscsi
  ```
  Note: The above option will only take effect during volume initialization. 

* Enhanced the cStor Pools to export usage statistics as prometheus metrics. (https://github.com/openebs/maya/pull/941). Each cStor Pool pod will have a new sidecar that collects the metrics.
* Enhanced the Jiva Volume replica rebuild process by eliminating the need to do a rebuild if the Replica already has all the required data to serve the IO. This will reduce the time taken to bring the volume into Read-Write mode, when all the Replicas go offline and are connected back. (https://github.com/openebs/jiva/pull/204)
* Enhanced the Jiva Volume - replica provisioning to pin the Replica’s to the nodes where they are initially scheduled using Kubernetes nodeAffinity. (https://github.com/openebs/maya/pull/1180). This feature helps avoid data loss caused by corner cases, where multiple Jiva Replica pods are evicted and scheduled to newer nodes due to some unforeseen events in the Cluster - like some other application or system pods causing OOM cases or accidentally draining then nodes where replica’s are scheduled or deleting a replica pod by the administrator.  

### Major Bugs Fixed
* Fixes an issue where NDM pods failed to start on nodes with selinux=on. (https://github.com/openebs/node-disk-manager/pull/242)
* Fixes an issue where cStor Volume with single replicas were shown to be in Degraded, rebuilding state. (https://github.com/openebs/cstor/pull/216)
* Fixes an issue where cStor Volume Replicas are stuck in rebuilding state, when more than one replica attempts to rebuild at the same time. (https://github.com/openebs/cstor/pull/224)
* Fixes an issue where clone of cStor Volume fails without an error message if the cloned volume is provided with a different capacity compared to the capacity of the source volume. (https://github.com/openebs/maya/pull/994)
* Fixes an issue where cStor Volume Replica status was not resynced once it went into `Error` state.(https://github.com/openebs/maya/pull/1181)
* Fixes an issue where user was able to delete a PVC, even if there were clones created from it, resulting in data loss for the cloned volumes. (https://github.com/openebs/maya/pull/919)
* Fixes an issue where cStor Volumes failed to provision if the `/var/openebs/` directory was not editable by cStor pods like in the case of SuSE Platforms. (https://github.com/openebs/maya/pull/1018).
* Fixes an issue where Jiva Volume - Target can mark a replica as offline if the replica takes longer than 30s to complete the sync/unmap IO. (https://github.com/openebs/jiva/pull/190)
* Fixes an issue where Jiva volume - Target would restart if the SPC SEND DIAGNOSTIC command was received. (https://github.com/openebs/gotgt/pull/18).
* Fixes an issue with Jiva volumes - causing a wrong replica to be selected as master when multiple restarts occur during replica rebuild. (https://github.com/openebs/jiva/pull/203).
* Fixes an issue with Jiva volume - space reclaim thread, that was erroring out with an exception if the replica is disconnected from the target. (https://github.com/openebs/jiva/pull/204).


### Backwards Incompatibilities
From 0.8.2: None.
For previous releases, please refer to the respective release notes and upgrade steps.

### Upgrade (In Progress)
Upgrade to 0.9 is supported only from 0.8.2 and follows a similar approach like earlier releases.
Upgrade OpenEBS Control Plane components
Upgrade Jiva PVs to 0.9, one at a time
Upgrade CStor Pools to 0.9 and its associated Volumes, one at a time.
Note that the upgrade uses the node labels to pin the Jiva replicas to the nodes where they are present. On node restart, these labels will disappear and can cause the replica to be not scheduled.
The scripts and detailed instructions for upgrade are available here.

### Uninstall
The recommended steps to uninstall are:
* delete all the OpenEBS PVCs that were created
* delete all the SPCs (in case of cStor)
* ensure that no volume or pool pods are pending in terminating state kubectl get pods -n <openebs namespace>
* ensure that no openebs custom resources are present kubectl get cvr -n <openebs namespace>
* delete the openebs either via helm purge or kubectl delete
* Uninstalling the OpenEBS doesn't automatically delete the CRDs that were created. If you would like to complete remove the CRDs and the associated objects, run the following commands:
  ```
  kubectl delete crd castemplates.openebs.io
  kubectl delete crd cstorpools.openebs.io
  kubectl delete crd cstorvolumereplicas.openebs.io
  kubectl delete crd cstorvolumes.openebs.io
  kubectl delete crd runtasks.openebs.io
  kubectl delete crd storagepoolclaims.openebs.io
  kubectl delete crd storagepools.openebs.io
  kubectl delete crd volumesnapshotdatas.volumesnapshot.external-storage.k8s.io
  kubectl delete crd volumesnapshots.volumesnapshot.external-storage.k8s.io
  kubectl delete crd volumesnapshots.volumesnapshot.external-storage.k8s.io
  kubectl delete crd disks.openebs.io
  kubectl delete crd cstorbackups.openebs.io
  kubectl delete crd cstorrestores.openebs.io
  kubectl delete crd cstorcompletedbackups.openebs.io
  ```

Note: As part of deleting the Jiva Volumes - OpenEBS launches scrub jobs for clearing the data from the nodes. The completed jobs need to be cleared using the following command: kubectl delete jobs -l openebs.io/cas-type=jiva -n <namespace>

### Limitations / Known Issues
* The current version of the OpenEBS volumes are not optimized for performance sensitive applications
* cStor Target or Pool pods can at times be stuck in a Terminating state. They will need to be manually cleaned up using kubectl delete with 0 sec grace period. Example: kubectl delete deploy <volume-target-deploy> -n openebs --force --grace-period=0
* cStor Pool pods can consume more Memory when there is continuous load. This can cross memory limit and cause pod evictions. It is recommended that you create the cStor pools by setting the Memory limits and requests.
* Jiva Volumes are not recommended if your use case requires snapshots and clone capabilities.
* Jiva Replicas use sparse file to store the data. When the application causing too many fragments (extents) to be created on the sparse file, the replica restart can cause replica take longer time to get attached to the target. This issue was seen when there were 31K fragments created.
* Volume Snapshots are dependent on the functionality provided by the Kubernetes. The support is currently alpha. The only operations supported are:
  * Create Snapshot, Delete Snapshot and Clone from a Snapshot Creation of the Snapshot - uses a reconciliation loop, which would mean that a Create Snapshot operation will be retried on failure, till the Snapshot has been successfully created. This may not be a desirable option in cases where Point in Time snapshots are expected.
* If you are using K8s version earlier than 1.12, in certain cases, it will be observed that when the node the target pod is offline, the target pod can take more than 120 seconds to get rescheduled. This is because target pods are configured with Tolerations based on the Node Condition, and TaintNodesByCondition is available only from K8s 1.12. If running earlier version, you may have to enable the alpha gate for TaintNodesByCondition. If there is an active load on the volume when the target pod goes offline, the volume will be marked as read-only.
* If you are using K8s version 1.13 or later, that includes the checks on ephemeral storage limits on the Pods, there is a chance that OpenEBS cstor and jiva pods can get evicted - because there are no ephemeral requests specified. To avoid this issue, you can specify the ephemeral storage requests in the storage class or storage pool claim. (https://github.com/openebs/openebs#2294)
* When disks used by a cStor Pool are detached and reattached, the cStor Pool may miss to detect this event in certain scenarios. A manual intervention may be required to bring the cStor Pool online. (https://github.com/openebs/openebs#2363)
* When the underlying disks used by cStor or Jiva volumes are under disk pressure due to heavy IO load, and if the Replicas taken longer than 60 seconds to process the IO, the Volumes will get into Read-Only state. In 0.8.1, logs have been added to the cstor and jiva replicas to indicate if IO has longer latency. (https://github.com/openebs/openebs#2337)
