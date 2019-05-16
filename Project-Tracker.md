Our Milestones are determined by the feedback received from community via [Slack](https://slack.openebs.io), [Meetup](https://www.meetup.com/OpenEBS-Bangalore-Meetup/), [Github Issues](https://github.com/openebs/openebs/issues). 

This page will focus on the immediate milestone at hand! And will record the progress of the previous milestones. 

## Milestone 0.9 ( Status : In Progress )
* Enhancements to cStor Operator to handle Pool Expansion and Volume scheduling
* OpenEBS Operator that abstracts the install and upgrade tasks
* Scheduling enhancements to pin targets to applications for Stateful Workloads

## Milestone 0.8.2 ( Status : Released April 15 2019 )

### Major Bugs Fixed
* Fixed an issue where a newly added cStor Volume Replica may not be successfully registered with the cStor target, if the cStor target tries to connect to Replica before the Replica is completely initialized. (https://github.com/openebs/cstor/pull/214)
* Fixed an issue with Jiva Volumes where target can mark the Replica as Timed out on IO, even when the Replica might actually be processing the Sync IO. Fixed by increasing the timeout check to be greater than the timeout set on the Sync IO. (https://github.com/openebs/jiva/pull/194)
* Fixed an issue with Jiva Volumes that would not allow for Replicas to re-connect with the Target, if the initial Registration failed to successfully process the hand-shake request. (https://github.com/openebs/jiva/pull/195)
* Fixed an issue with Jiva Volumes that would cause Target to restart when a send diagnostic command was received from the client. (https://github.com/openebs/jiva/pull/197)
* Fixed an issue causing PVC to be stuck in pending state, when there were more than one PVCs associated with an Application Pod. (https://github.com/openebs/maya/pull/1045)
* Fixed an issue causing cStor Volume Replica CRs to be stuck, when the OpenEBS namespace was being deleted. (https://github.com/openebs/maya/pull/955)

### New Capabilities
* Support for new Storage Policies: 
  - Pool Tolerations ( Applicable to cStor Pools) (https://github.com/openebs/maya/pull/1007). 
    Pool Tolerations policy can be used to allow scheduling of cStor Pool Pods on nodes with taints. The Tolerations can be specified in the cStor SPC as follows, where t1, t2 represent the taints and the conditions as expected by Kubernetes.
    ```
      name: cstor-sparse-pool
      annotations:
        cas.openebs.io/config: |
          - name: Tolerations
            value: |-
              t1:
                effect: NoSchedule
                key: nodeA
                operator: Equal
              t2:
                effect: NoSchedule
                key: app
                operator: Equal
                value: storage
    ```    

## Milestone 0.8.1 ( Status : Completed: Feb 22 2019 )

### New Capabilities
* Support for new Storage Policies: 
  - TargetTolerations ( Applicable to both cStor and Jiva volumes) (https://github.com/openebs/maya#921). TargetTolerations policy can be used to allow scheduling of cStor or Jiva Target Pods on nodes with taints. The TargetTolerations can be specified in the StorageClass as follows, where t1, t2 represent the taints and the conditions as expected by Kubernetes.
    ```
    annotations:
      cas.openebs.io/config: |
        - name: TargetTolerations
          value: |
            t1:
              key: "key1"
              operator: "Equal"
              value: "value1"
              effect: "NoSchedule"
            t2:
              key: "key1"
              operator: "Equal"
              value: "value1"
              effect: "NoExecute"    
    ```
  - ReplicaTolerations ( Applicable to Jiva volumes) (https://github.com/openebs/maya#921). ReplicaTolerations policy can be used to allow scheduling of Jiva Replica Pods on nodes with taints. The ReplicaTolerations can be specified in the StorageClass as follows, where t1, t2 represent the taints and the conditions as expected by Kubernetes
    ```
    annotations:
      cas.openebs.io/config: |
        - name: ReplicaTolerations
          value: |
            t1:
              key: "key1"
              operator: "Equal"
              value: "value1"
              effect: "NoSchedule"
            t2:
              key: "key1"
              operator: "Equal"
              value: "value1"
              effect: "NoExecute"    
    ```
  - TargetNodeSelector policy can be used with cStor volumes as well(https://github.com/openebs/maya#914). TargetNodeSelector policy can be specified in the Storage Class as follows, to pin the targets to certain set of Kuberenetes nodes labelled as `node: storage-node` :
    ```
    annotations:
       openebs.io/cas-type: cstor
       cas.openebs.io/config: |
        - name: TargetNodeSelector
          value: |-
            node: storage-node
    ```
  - ScrubImage (Applicable to Jiva Volumes) (https://github.com/openebs/maya#936). After the Jiva volumes are deleted, a Scrub job is scheduled to clear the data. The container used to complete the scrub job is available at `quay.io/openebs/openebs-tools:3.8`. For deployments where the images can't be downloaded from the Internet, this image can be hosted locally and the location specified using the ScrubImage policy in the StorageClass as follows:
    ```
    annotations:
      cas.openebs.io/config: |
        - name: ScrubImage
          value: localrepo/openebs-tools:latest
    ```
### Enhancements
* Enhanced the documentation for better readability and revamped the guides for cStor Pool and Volume provisioning.
* Enhanced the quorum handling logic in cStor volumes to reach quorum in a quicker way by optimizing the retries and timeouts required to establish the quorum.(https://github.com/openebs/zfs#182)
* Enhanced the cStor Pool Pods to include a Liveness check to fail fast if the underlying disks have been detached. (https://github.com/openebs/maya#894)
* Enhanced the cStor Volume - Target Pods to get reschedule faster in the event of a node failure. (https://github.com/openebs/maya#894)
* Enhanced the cStor Volume Replica placement to distribute randomly between the available Pools. Prior to this fix, the Replicas were always placed on the first available Pool. In case the Volumes are launched with Replica count of 1, all the replicas were scheduled onto the first Pool only. (https://github.com/openebs/maya#910)
* Enhanced the Jiva and cStor provisioner to set the upgrade strategy in respective deployments to recreate. (https://github.com/openebs/maya#923)
* Enhanced the node-disk-manager to fetch additional details about the underlying disks via [openSeaChest](https://github.com/Seagate/openSeaChest). The details will be fetched for devices that support them.  (https://github.com/openebs/node-disk-manager#185)
  A new section called “Stats” is added that will include the information like:
  ```
  Stats:
    Device Utilization Rate:  0
    Disk Temperature:
      Current Temperature:   0
      Highest Temperature:   0
      Lowest Temperature:    0
    Percent Endurance Used:  0
    Total Bytes Read:        0
    Total Bytes Written:     0
  ```
* Enhanced the node-disk-manager to add additional information to the DiskCRs like if the disks is partitioned or has a filesystem on it. (https://github.com/openebs/node-disk-manager#197)
  FileSystem and Partition details will be included in the Disk CR as follows:
  ```
  partitionDetails:
    - fileSystemType: None
      partitionType: "0x83"
    - fileSystemType: None
      partitionType: "0x8e"
  ```
  If the disk is formatted as a whole with a filesystem
  ```
  fileSystem: ext4
  ```
* Enhanced the Disk CRs to include a property called managed, that will indicate whether node-disk-manager should modify the Disk CRs. When managed is set to false, node-disk-manager will not update the status of the Disk CRs. This is helpful in cases, where administrators would like to create Disk CRs for devices that are not yet supported by node-disk-manager like partitioned disks or nvme devices. A sample YAML for specifying a custom disk can be found [here](https://github.com/openebs/node-disk-manager/blob/master/samples/custom-disk.yaml).  (https://github.com/openebs/node-disk-manager#192)
* Enhance the debuggability of cstor and jiva volumes by adding additional details about the IOs in the CLI commands and logs. For more details check:
  - openebs/zfs#165
  - openebs/zfs#190
  - openebs/zfs#184
  - openebs/jiva#186
  - openebs/maya#891
* Enhanced uZFS to include the `zpool clear` command (https://github.com/openebs/zfs#186) (https://github.com/openebs/zfs#187)
* Enhanced the OpenEBS CRDs to include custom columns to be displayed in `kubectl get ..` output of the CR. This feature requires K8s 1.11 or higher. (https://github.com/openebs/maya#925)
  The sample output looks as follows:
  ```
  $ kubectl get csp -n openebs
  NAME                     ALLOCATED   FREE    CAPACITY    STATUS    TYPE       AGE
  sparse-claim-auto-lja7   125K        9.94G   9.94G       Healthy   striped    1h

  $ kubectl get cvr -n openebs
  NAME                                                              USED  ALLOCATED  STATUS    AGE
  pvc-9ca83170-01e3-11e9-812f-54e1ad0c1ccc-sparse-claim-auto-lja7   6K    6K         Healthy   1h

  $ kubectl get cstorvolume -n openebs
  NAME                                        STATUS    AGE
  pvc-9ca83170-01e3-11e9-812f-54e1ad0c1ccc    Healthy   4h

  $ kubectl get disk
  NAME                                      SIZE          STATUS   AGE
  sparse-5a92ced3e2ee21eac7b930f670b5eab5   10737418240   Active   10m
  ```
### Major Bugs Fixed
* Fixed an issue where cStor target was not rebuilding the data onto replicas, after the underlying cStor Pool was recreated with new disks. This scenario occurs in Cloud Provider or Private Cloud with Virtual Machine deployments, where ephemeral disks are used to create cstor pools and after a node reboot, the node comes up with new ephemeral disks. (https://github.com/openebs/zfs#164) (https://github.com/openebs/maya#899) 
* Fixed an issue where cstor volume causes timeout for iscsi discovery command and can potentially trigger a K8s vulnerability that can bring down a node with high RAM usage. (https://github.com/openebs/istgt#231)
* Fixed an issue where cStor iSCSI target was not confirming to iSCSI protocol w.r.t immediate bit during discovery phase. (https://github.com/openebs/istgt#231)
* Fixed an issue where some of the internal snapshots and clones created for cStor Volume rebuild purpose were not cleaned up. (https://github.com/openebs/zfs#200)
* Fixed an issue where Jiva Replica Pods continued to show running even when the underlying disks were detached. The error is now handled and Pod is restarted. (https://github.com/openebs/openebs#1387)
* Fixed an issue where Jiva Replicas that have large number of sparse extent files created would timeout in connecting to their Jiva Targets. This will cause data unavailability, if the Target can’t establish quorum with already connected replicas. (https://github.com/openebs/jiva#184)
* Fixed an issue where node-disk-manager pods were not getting upgraded to latest version, even after the image version was changed. (https://github.com/openebs/node-disk-manager#200)
* Fixed an issue where ndm would get into CrashLoopBackoff when run in unprivileged mode (https://github.com/openebs/node-disk-manager#198)
* Fixed an issue with mayactl in displaying cStor volume details, when cStor target is deployed in its PVC namespace. (https://github.com/openebs/maya#891)

### Backwards Incompatibilities
* From 0.8.0:
  -  `mayactl` snapshot commands are deprecated in favor of the `kubectl` approach of taking snapshots.  snapshot` commands.
* For previous releases, please refer to the respective release notes and upgrade steps. 

### Upgrade 
Upgrade to 0.8.1 is supported only from 0.8.0 and follows a similar approach like earlier releases.
- Upgrade OpenEBS Control Plane components
- Upgrade jiva PV at a time to 0.8.1, one at a time
- Upgrade cStor Pools to 0.8.1 and its associated Volumes, one at a time.

Note that the upgrade uses the node labels to pin the Jiva replicas to the nodes where they are present. On node restart, these labels will disappear and can cause the replica to be not scheduled.

The scripts and detailed instructions for upgrade are available [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades).

### Uninstall 
- The recommended steps to uninstall are:
  * delete all the OpenEBS PVCs that were created
  * delete all the SPCs (in case of cStor) 
  * ensure that no volume or pool pods are pending in terminating state `kubectl get pods -n <openebs namespace>`
  * ensure that no openebs custom resources are present `kubectl get cvr -n <openebs namespace>`
  * delete the openebs either via helm purge or `kubectl delete`
- Uninstalling the OpenEBS doesn't automatically delete the CRDs that were created. If you would like to complete remove the CRDs and the associated objects, run the following commands:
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
  ```
- As part of deleting the Jiva Volumes - OpenEBS launches scrub jobs for clearing the data from the nodes. The completed jobs need to be cleared using the following command:
  `kubectl delete jobs -l openebs.io/cas-type=jiva -n <namespace>`

### Limitations / Known Issues
* The current version of the OpenEBS volumes are not optimized for performance sensitive applications
* cStor Target or Pool pods can at times be stuck in a Terminating state. They will need to be manually cleaned up using kubectl delete with 0 sec grace period. Example: `kubectl delete deploy <volume-target-deploy> -n openebs --force --grace-period=0`
* cStor Pool pods can consume more Memory when there is continuous load. This can cross memory limit and cause pod evictions. It is recommend that you create the cStor pools by setting the Memory limits and requests.
* Jiva Volumes are not recommended if your use case requires snapshots and clone capabilities.
* Jiva Replicas use sparse file to store the data. When the application causing too many fragments (extents) to be created on the sparse file, the replica restart can cause replica take longer time to get attached to the target. This issue was seen when there were 31K fragments created.
* Volume Snapshots are dependent on the functionality provided by the Kubernetes. The support is currently alpha. The only operations supported are:
* Create Snapshot, Delete Snapshot and Clone from a Snapshot
  Creation of the Snapshot - uses a reconciliation loop, which would mean that a Create Snapshot operation will be retried on failure, till the Snapshot has been successfully created. This may not be an desirable option in cases where Point in Time snapshots are expected.
* If you using K8s version earlier than 1.12, in certain cases, it will be observed that when the node the target pod is offline, the target pod can take more than 120 seconds to get rescheduled. This is because, target pods are configured with Tolerations based on the Node Condition, and TaintNodesByCondition is available only from K8s 1.12. If running earlier version, you may have to enable the alpha gate for TaintNodesByCondition. If there is active load on the volume when the target pod goes offline, the volume will be marked as read-only.
* If you are using K8s version 1.13 or later, that includes the checks on ephemeral storage limits on the Pods, there is a chance that OpenEBS cstor and jiva pods can get evicted - because there are no ephemeral requests specified. To avoid this issue, you can specify the ephemeral storage requests in the storage class or storage pool claim. (https://github.com/openebs/openebs#2294)
* When disks used by a cStor Pool are detached and reattached, the cStor Pool may miss to detect this event in certain scenarios. A manual intervention may be required to bring the cStor Pool online. (https://github.com/openebs/openebs#2363)
* When the underlying disks used by cStor or Jiva volumes are under disk pressure due to heavy IO load, and if the Replicas taken longer than 60 seconds to process the IO, the Volumes will get into Read-Only state. In 0.8.1, logs have been added to the cstor and jiva replicas to indicate if IO has longer latency. (https://github.com/openebs/openebs#2337)


### Notes for Contributors
* openebs/jiva:
  - The unused code related to qcow, tcmu and tgt has been removed from the repository.
* openebs/maya:
  - Several enhancements were made to the exporter code to make it more generic and increase the reuse. 
  - Provisioning of cStor Pools has been refactored to make it more modular and make it easier to add/remove pools easily in the future.



## Milestone 0.8 ( Status : Completed: Dec 7 2018 )

### New Capabilities
* Support for creating instant Snapshots on cStor volumes that can be used for both data protection or data warm-up usecases. The snapshots can be taken using `kubectl` by providing an `VolumeSnapshot` YAML as shown below:
  ```
  apiVersion: volumesnapshot.external-storage.k8s.io/v1
  kind: VolumeSnapshot
  metadata:  
    name: <snapshot-name>
    namespace: default
  spec:
    persistentVolumeClaimName: <cstor-pvc-name>
  ```
  cStor Volume Snapshot creation is controlled by the cStor Target Pod by flushing all the pending IOs to the Replicas and requesting each of the Replica to take snapshot. cStor Volume Snapshot can be taken as long as two Replicas are Healthy.

  Since snapshots can be managed via `kubectl`, you can setup your own K8s cron job that can take period snapshots etc., 

* Support for creating a clone PVs from a previously taken snapshot. Clones can be used for both recovering data from a previously taken snapshot or for optimizing the application startup time. Application startup time can be reduced in usecases where an application pod requires some kind of seed data to be available. With clones support, user can setup a seed volume and fill it with the data. Create a snapshot with the seed data. When the application are launched, the PVCs can be setup to create Cloned PVs from the seed data snapshot. cStor Clones are also optimized for minimizing the capacity overhed. cStor Clones are reference based and need capacity only for new or modified data.

  Clones can be created using the `PVC` YAML as shown below:
  ```
  apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: <cstor-clone-pvc-name>
    namespace: default
    annotations:
      snapshot.alpha.kubernetes.io/snapshot: <snapshot-name>
  spec:
    storageClassName: openebs-snapshot-promoter
    accessModes: [ "ReadWriteOnce" ]
    resources:
      requests:
        storage: 5Gi
  ```
  Note that, the requested storage specified (like `5Gi` in the above example) should match the requested storage on the `<cstor-pvc-name>`. `<cstor-pvc-name>` is the PVC on which the snapshot was taken. 

* Support for providing the runtime status of the cStor Volumes and Pools via kubectl describe commands. For example:
  - cStor Volume Status can be obtained by `kubectl describe cstorvolume <cstor-pv-name> -n <openebs-namespace>`. The status reported will contain information as shown below and more:
    ```
    Status:
      Phase:  Healthy
      Replica Statuses:
        Replica Id:           15041373535437538769
        Status:               Healthy
        Up Time:              14036
        Replica Id:           6608387984068912137
        Status:               Healthy
        Up Time:              14035
        Replica Id:           17623616871400753550
        Status:               Healthy
        Up Time:              14034
    ```
  - Similarly, each cStor Pool status can also be fetched by a `kubectl describe csp <pool-name> -n <openebs-namespace>`. The details shown are:
    ```
    status:
      capacity:
        free: 9.62G
        total: 9.94G
        used: 322M
      phase: Healthy
    ```
  - The above describe command for cStor Volume - can also show details like the number of IOs currently inflight to Replica and details of how the Volume status has changed via Kubernetes events. 
  - The interval between updating the status can be configured via Storage Policy - `ResyncInterval`. The default sync interval is `30s`.
 - The status of the Volume or Pool can be in - `Init`, `Healthy`, `Degraded`, `Offline`, `Error`.  

* Support for new Storage Policies for cStor Volumes such as:
  - Target Affinity: (Applicable to both both jiva and cStor Volumes) The stateful workloads access the OpenEBS Storage by connecting to the Volume Target Pod. This policy can be used to co-locate volume target pod on the same node as workload to avoid conditions like: 
    * network disconnects between the workload node and target node
    * shutting down of the node on which volume target pod is scheduled for maintenance.
    In the above cases, if the restoration of network, pod or node takes more than 120 seconds, the workload loses connectivity to the storage.
    This feature makes use of the Kubernetes Pod Affinity feature that is dependent on the Pod labels. User will need to add the following label to both Application and PVC.
    ```
    labels:
      openebs.io/target-affinity: <application-unique-label>
    ```
    Example of using this policy can be found [here](https://github.com/openebs/openebs/blob/master/k8s/demo/fio/demo-fio-jiva-taa.yaml).

    *Note that this Policy only applies to Deployments or StatefulSets with single workload instance.*

  - Target Namespace: (Applicable to only cStor volumes). By default the cStor target pods are scheduled in a dedicated openebs namespace. The target pod also is provided with openebs service account so that it can access the Kubernetes Custom Resource called `CStorVolume` and `Events`. 
    This policy, allows the Cluster administrator to specify if the Volume Target pods should be deployed in the namespace of the workloads itself. This can help with setting the limits on the resources on the target pods, based on the namespace in which they are deployed. 
    To use this policy, the Cluster administrator could either use the existing openebs service account or create a new service account with limited access and provide it in the StorageClass as follows:
    ```
      annotations:
        cas.openebs.io/config: |
          - name: PVCServiceAccountName
            value: "user-service-account"
    ```
    The sample service account can be found [here](https://github.com/openebs/openebs/blob/master/k8s/ci/maya/volume/cstor/service-account.yaml)

* Support for sending anonymous analytics to Google Analytics server. This feature can be disabled by setting the maya-apiserver environment flag - `OPENEBS_IO_ENABLE_ANALYTICS` to false. Very minimal information like the K8s version and the type of volumes being deployed is collected. No sensitive information like the names or IP addresses are collected. The details collected can be viewed [here](https://github.com/openebs/maya/tree/master/pkg/usage).

### Enhancements
* Enhance the metrics reported from cStor and jiva Volumes to include target and replica status.
* Enhance the volume metrics exporter to provide metrics in json format. 
* Enhance the maya-apiserver API to include a stats api that will pass through the request to the respective volume exporter metrics API. 
* Enhance cStor storage engine to be resilient against replica failures and cover several corner cases associated with rebuild replica. 
* Enhance jiva storage engine to clear up the space occupied by temporary snapshots taken by the replicas during replica rebuild. 
* Enhance jiva storage engine to support sync and unmap IOs. 
* Enhance CAS Templates to allow invoking REST API calls to non Kubernetes services.
* Enhance CAS Templates to support an option to disable a Run Task. 
* Enhance CAS Templates to include .CAST object which will be available for Run Tasks. .CAST contains information like openebs and kubernetes versions. 
* Enhance the maya-apiserver installer code to remove the dependency on the config map and to determine and load the CAS Templates based on maya-apiserver version. When maya-apiserver is upgraded from 0.7 to 0.8 - a new set of default CAS Templates will be available for 0.8. 
* Enhance mayactl (CLI) to include bash or zsh completion support. User needs to run : source <(mayactl completion bash). 
* Enhance the volume provisioning to add Prometheus annotations for scrape and port to the volume target pods.
* Enhance the build scripts to push commit tagged images and also add support for GitLab based CI. 
* Enhance the CI scripts in each of the repos to cover new features.
* 250+ PRs merged from the community fixing the documentation, code style/lint and add missing unit tests across various repositories.

### Major Bugs Fixed
* Fixed an issue where cStor pool can become inaccessible if two pool pods attempt to access the same disks. This can happen during pool pod termination/eviction, followed by immediately scheduling a new pod on the same node.
* Fixed an issue where cStor pool can restart if one of the cstor volume target pod is restarted.  
* Fixed an issue with auto-creation of cStor Pools using SPC and type as mirrored. The type was being ignored during the pool creation.
* Fixed an issue with recreating the cStor Pool by automatically selecting Disks. A check has been added to only pick the Active Disks on the node.
* Fixed an issue with Provisioning of cStor Volume by creating the Replica even if the Pool is Offline during the provisioning. After the Pool comes back online, the Replica will be created on the Pool. 

### Backwards Incompatibilities
- None from 0.7.0
- For previous releases, please refer to the respective release notes and upgrade steps. Upgrade to 0.8.0 is supported only from 0.7.0.

### Limitations / Known Issues
- The current version of the OpenEBS volumes are not optimized for performance sensitive applications
- cStor Target or Pool pods can at times be stuck in a Terminating state. They will need to be manually cleaned up using kubectl delete with 0 sec grace period. Example: 
  `kubectl delete deploy <volume-target-deploy> -n openebs --force --grace-period=0`
- cStor Pool pods can consume more Memory when there is continuous load. This can cross memory limit and cause pod evictions. It is recommend that you create the cStor pools by setting the Memory limits and requests.  
- Jiva Volumes are not recommended if your use case requires snapshots and clone capabilities.
- Jiva Replicas use sparse file to store the data. When the application causing too many fragments (extents) to be created on the sparse file, the replica restart can cause replica take longer time to get attached to the target. This issue was seen when there were 31K fragments created. 
- Volume Snapshots are dependent on the functionality provided by the Kubernetes. The support is currently alpha. The only operations supported are:
  - Create Snapshot, Delete Snapshot and Clone from a Snapshot
  - Creation of the Snapshot - uses a reconciliation loop, which would mean that a Create Snapshot operation will be retried on failure, till the Snapshot has been successfully created. This may not be an desirable option in cases where Point in Time snapshots are expected.
- If you using K8s version earlier than 1.12, in certain cases, it will be observed that when the node the target pod is offline, the target pod can take more than 120 seconds to get rescheduled. This is because, target pods are configured with Tolerations based on the Node Condition, and TaintNodesByCondition is available only from K8s 1.12. If running earlier version, you may have to enable the alpha gate for TaintNodesByCondition. If there is active load on the volume when the target pod goes offline, the volume will be marked as read-only. 

### Notes to Upgrade
The upgrade is supported from 0.7.0 and follow a similar approach like earlier releases.
- Upgrade OpenEBS Control Plane components
- Upgrade jiva PV at a time to 0.8.0, one at a time
- Upgrade cStor Pools to 0.8.0 and its associated Volumes, one at a time. 

Note that the upgrade uses the node labels to pin the Jiva replicas to the nodes where they are present. On node restart, these labels will disappear and can cause the replica to be not scheduled.

The scripts and detailed instructions for upgrade are available [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades).

### Notes to Uninstall 
- The recommended steps to uninstall are:
  * delete all the OpenEBS PVCs that were created
  * ensure that no volume or pool pods are pending in terminating state `kubectl get pods -n <openebs namespace>`
  * delete the StorageClass related to OpenEBS
  * delete all the SPCs (in case of cStor) 
  * delete the openebs either via helm purge or `kubectl delete`
- Uninstalling the OpenEBS doesn't automatically delete the CRDs that were created. If you would like to complete remove the CRDs and the associated objects, run the following commands:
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
  ```
- As part of deleting the Jiva Volumes - OpenEBS launches scrub jobs for clearing the data from the nodes. The completed jobs need to be cleared using the following command:
  `kubectl delete jobs -l openebs.io/cas-type=jiva -n <namespace>`
  
### Notes for Contributors
- openebs/maya:
  - All the provisioning is now done via the CAS templates. The older unused code has been deleted. 
  - mayactl - info command has been renamed as describe. 
  - mayactl - describe and stats commands have been refactored to only interact with the maya-apiserver. The calls that were earlier made directly to the volume target are now routed through maya-apiserver.
  - mayactl snapshot commands are removed in favor of using kubectl for creating the snapshots. 
  - cstor-volume-mgmt includes a gRPC server that supports snapshot API. 
- openebs/cstor repo has been deprecated and the build scripts that were hosted in openebs/cstor repo have been moved to respective repositories like - openebs/zfs and openebs/istgt.
- openebs/openebs:
  - E2e tests are being migrated to openebs/litmus and status of the CI can be viewed from https://openebs.ci
  - In the coming releases, the e2e folder will be removed and openebs/openebs will only host the design documents and the sample YAMLs. 
  - OpenEBS custom helm chart will be deprecated in favor of helm/stable/openebs chart.


---
## Milestone 0.7.2 ( Status : Completed: Nov 19 2018 )

### New Capabilities
* Support for clearing space used by the Jiva Replica after the Jiva Volume is deleted. The space reclaim is done by scheduling a Kubernetes Job. Note: If your cluster setup requires lots of OpenEBS volumes to be created and deleted, you will need to setup a cron job to clear the completed jobs. This is required, till Kubernetes feature [TTL Mechanism for Finished Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/jobs-run-to-completion/#ttl-mechanism-for-finished-jobs) is supported. 
* Support for a storage policy that can disable the Jiva Volume Space reclaim. Please add the following to your StorageClasses, if you would like to disable Jiva Volume Space reclaim (or in other words - retain the volume data post PVC deletion). 
  ```
    cas.openebs.io/config: |
      - name: RetainReplicaData
        enabled: true  
  ```
* Support for a storage policy to allow scheduling the Jiva Target Pods on the same node as the Application Pod. This feature makes use of the Kubernetes Pod Affinity feature that is dependent on the Pod labels. You will need to add the following label to both Application and PVC. 
  ```
  labels:
    openebs.io/target-affinity: <application-unique-label>
  ```

### Bugs Fixed
* Fixed an issue where internal snapshots created for rebuilding were getting deleted in case of errors in opening or holding the snapshots.
* Fixed an issue in sending cStor volume metrics to Prometheus like uptime, read/write block count and read/write time(ns)


---

## Milestone 0.7.1 ( Status : Completed : Nov 1 2018 )

### New Capabilities
* Support for using OpenEBS PVs as Block Devices for Application Pods

### Bugs Fixed
* Fixed an issue with PVs not getting created when capacity had "i" suffix
* Fixed an issue with cStor Target Pod stuck in terminating state due to shared hostPath
* Fixed an issue with FSType from StorageClass not being configured on PV
* Fixed an issue with NDM discovering capacity of disks via CDB16
* Fixed an issue with PV name generation exceeding 64 characters. PVC UUID will be used as PV Name. 
* Fixed an issue with cStor Pool Pod terminating when there is an abrupt connection break
* Fixed an issue with cStor Volume clean-up failure blocking new volumes from being created. 

---
## Milestone 0.7 ( Status : Completed : Sept 9 2018 )

### Backwards Incompatibilities
* _(Changed)_ Volume Policies should be specified in StorageClass annotations, as opposed to specifying under StorageClass parameters or as environment variables for maya-apiserver. From this release on wards, Volume Policies should be specified using `openebs.io/config` annotation. For more details please refer to this [document](https://docs.openebs.io/docs/next/storagepolicies.html).
* _(Changed)_ Volume monitoring metrics exposed by the Jiva Target for Reads, Writes, ReadBytes and WriteBytes will return a cumulative value. If you are using these metrics from Prometheus, you will need to use the `Increase` on values to get the IOPS or Bandwidth of a OpenEBS Volume.
* _(Changed)_ OpenEBS control plane (specifically m-apiserver) when upgraded/installed to 0.7 will create a default Jiva Storage Pool named `default`. The path of this default pool will be specified as `/var/openebs`. In case of upgrade from older releases and if there is an existing Storage Pool named `default` - its path will get overwritten as `/var/openebs`. We recommend you to rename your customized StoragePool (which might involve updating your StorageClass) with any other name than `default`.


### New Capabilities
* **_OpenEBS Control Plane (maya-apiserver) now supports a pluggable provisioning engine_**, that can be used to easily translate the Volume Policies specified in the StorageClass into corresponding OpenEBS Volume - Kubernetes objects like Deployments, Services, Custom Resources etc. This feature involves two aspects:
  - A set of custom resources - that can be used to define a template using which the Kubernetes objects will be deployed. (Called - CAS Templates and RunTasks )
  - An engine component that converts the above templates into actual objects by using the provided configuration via StorageClass. (Called - CAS Engine)
  

  This feature is moved from *alpha* to **beta** in this release. 
  
  _Note: This feature introduced a non-backward compatible change in the way volume policies were defined in 0.6 in a StorageClass. The upgrade procedure can help with migrating the volume policies to the new format._

* **_OpenEBS is integrated with Node Disk Manager (NDM)_** Release 0.1 (alpha). NDM is installed as DaemonSet. NDM will discover the block devices attached to your Kubernetes Nodes and add them as Kubernetes Custom Resources called Disks. NDM can be configured as follows:
  - Creation of sparse disks and size. (Default enabled. Location: `/var/openebs/sparse`, size: `10GB`). Sparse disk feature is provided for you to try out the functionality exposed via NDM and also make use of the disks for trying out cStor Volumes.
  - Specify the nodes on which NDM should be running using the standard Kubernetes node-selector or taints/toleration feature. (Default - installed on all kubernetes nodes). 


  Check the release notes for NDM v0.1 [here](https://github.com/openebs/node-disk-manager/releases)

* **_OpenEBS added support for a new type of CAS storage engine called cStor_** To use this storage, the StorageClass should add a new annotation specifying type as “openebs.io/cas-type: cstor”. cStor Storage is built using the same construct like - a target container that exposes iSCSI block volumes and a set of containers to which data will be replicated. The containers that store the data are called cStor Pool containers since, these can accommodate data from more than one OpenEBS Volume. Some interesting features of cStor OpenEBS Volumes:
  - The number of containers per volume are reduced. 
  - cStor Pool container can save the data directly onto the underlying block disks. 
  - cStor Pool containers are much more efficient in managing the storage in terms of providing capabilities like thin-provisioning, checksums, compression, etc. as the core engine has been forked out of OpenZFS technology. 
  - cStor Pool are represented by a Custom Resource called cStor Storage Pool (csp). cStor Pool is provided with the list of block devices, on which the cStor Pool should be created. 
  - A new operator called StoragePoolClaim (SPC) watcher has been introduced, that allows the users to define an SPC with the desired type of disks to be used and number of pools to be created. The spc-watcher will query the Kubernetes to check for Disk that matches the requested type and creates the cStor Storage Pools, by spreading them out on the different nodes. 
  - cStor Pools can also be created by specifying a particular set of Disks in the SPCs.
  - User can specify set of cStor Storage Pools where the Volume data should be located by specifying the SPC as a volume policy:
     ```
        cas.openebs.io/config: |
          - name: StoragePoolClaim
            value: "cstor-sparse-pool"
     ```

  The feature status for OpenEBS cStor Volume is **_alpha_**. Please use this for exploring the way cStor volumes work and provide us the feedback. Some known limitations are:
  - Volumes are not equally distributed among the pools yet. Say, there are 4 pools matching a given SPC, the volumes marked for that SPC will be provisioned only on the first 3 pools. 
  - cStor Pools support over provisioning. So it is possible that more volumes are provisioned than can be supported when usage reaches maximum capacity. Alerts for over provisioning are not implemented yet. 
  - Once pools are provisioned, changing the configuration of the Volume or cStor Pools are not implemented yet. 
  - Though Snapshot and Clones are already supported by the underlying cStor engine, the workflow for using them via the kubectl snapshot commands is not implemented yet.

### Enhancements
- OpenEBS Maya API Server includes an installer framework that can be used to load Kubernetes objects on startup. Some of the objects like CRDs that were installed via the operator/helm charts are now loaded by Maya API Server
- OpenEBS Maya API Server when installed will automatically create a Jiva and cStor Default Storage Pools and Storage Classes
- OpenEBS Provisioner will now create a Unique PV name that will include PVC name and its namespace, instead of a UUID.
- Jiva supports a new API that can be used to purge its data files. In the coming releases, this will be integrated into the delete PVC workflow.
 
### Bugs Fixed
- Fixed an issue where stale PVs can get created if provisioner restarts before completing a volume creation request. Before initiating a create request, provisioner will try to re-use a volume if it was already created.
- Fixed an issue where PV and corresponding Jiva controller and replica pods were not getting deleted, if the provisioner had moved to a different node.
- Fixed a memory leak issue in Jiva caused due to monitoring clients requesting for metrics on non-metrics ports.
- Fixed an issue where a restarted Jiva target will never connect with its Replicas if the first Replica that tried to re-register restarts, and comes up with a different IP

### Limitations / Known Issues
- cStor Target or Pool pods can at times be stuck in a Terminating state. They will need to be manually cleaned up using kubectl delete with 0 sec grace period. 
- Jiva target to Replica message protocol has been enhanced to handle the write errors. This change in the data exchanges causes the older replicas to be incompatible with the newer target and vice versa. The upgrade involves shutting down all the replicas before launching them with new version. Since the volume requires target and at least 2 replicas to be online, chances of volumes getting into read-only state during upgrade are higher. A manual intervention will be required to recover the volume. 
- For OpenEBS volumes configured with more than 1 replica, at least more than half of replica's should be online for the Volume to allow Read and Write. In the upcoming releases, with cStor data engine, Volumes can be allow Read/Write when there is at least one replica in ready state.
- This release contains a preview support for cloning a OpenEBS Volume from a snapshot. This feature only supports single replica for a cloned volume, which is intended to be used for temporarily spinning up a new application pod for recovering lost data from previous snapshot.
- In the course of testing for different platforms, with a three node/replica openebs volume and shutting down of one of the three nodes, there was a intermittent case where one of the 2 remaining replica also had restarted.
- The openebs target (controller) pod depends on the Kubernetes node tolerations to reschedule the pod in the event of a node failure condition. For this feature to work, TaintNodesByCondition alpha feature should be enabled in the Kubernetes.   In scenario where openebs target(controller) is not rescheduled or is back to running with 120 seconds, the volume will get into read-only state and a manual intervention is required to make the volume as read-write.
- The current version of the OpenEBS volumes are not optimized for performance sensitive applications

### Notes to Upgrade
The upgrade is supported from 0.6.0 and follow a similar approach like earlier releases.
- Upgrade OpenEBS Control Plane components and run the following additional steps:
  * patch the StorageClasses with the changed volume policy annotations. 
  * verify that `default` Jiva StoragePool is as per your cluster requirements
- Upgrade one PV at a time to 0.7.0

The scripts and detailed instructions for upgrade are available [here](https://github.com/openebs/openebs/tree/master/k8s/upgrades).

### Notes to Uninstall 
- The recommended steps to uninstall are:
  * delete all the OpenEBS PVCs that were created
  * delete all the SPCs (in case of cStor) 
  * ensure that no volume or pool pods are pending in terminating state `kubectl get pods -n <openebs namespace>`
  * delete the openebs either via helm purge or `kubectl delete`
- Uninstalling the OpenEBS doesn't automatically delete the CRDs that were created. If you would like to complete remove the CRDs and the associated objects, run the following commands:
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
  ```
  

### Notes for Contributors
- maya-apiserver has enhanced its REST API for volume provisioning. A new Spec called CASVolume is used. Provisioner and mayactl have been updated to use this new API.
- jiva - now has several log messages revisited and modified to provide additional information that can help during support.
- jiva - added locks around all the data structures used during the REST API processing. For instance - metrics API and the IO were accessing the same data structures.
- jiva - design and implementation are underway to reduce the capacity overhead incurred by the Jiva volumes when replica restarts.
- maya-apiserver still has the code for older way of provisioning that needs to be cleared. The pluggable storage engine code has been added with a new set of requests. Follow the code for CAS Volume types.


## Milestone 0.6 ( Status : Completed: 20 July 2018 )

### New Capabilities / Enhancements
- Integrate the Volume Snapshots capabilities with Kubernetes Snapshot controller
- Enhance maya-apiserver to use CAS Templates for orchestrating new Storage Engines
- Enhance mayactl to provide additional details about volume such as - replica status, node details where replicas are running. 
- Enhance maya-apiserver to schedule Replica Pods on specific nodes using nodeSelector
- Enhance provisioner and maya-apiserver to allow specifying cross AZ scheduling of Replica Pods. 
- Support for deploying OpenEBS via Kubernetes stable helm charts
- openebs-operator.yaml is modified to run openebs pods in its own namespace `openebs`
- Enhance e2e tests to simulate chaos at different layers like - CPU, RAM, Disk, Network, and Node

### Major Issues Fixed
- Fixed an issue where intermittent connectivity errors between controller and replica caused iSCSI initiator to mark the volume as read-only. [openebs/gotgt#15](https://github.com/openebs/gotgt/pull/15)
- Fixed an issue where intermittent connectivity errors were causing the controller to silently drop the replicas and mark the Volumes as read-only. The replicas dropped in this way were not getting re-added to the Controller. [openebs/jiva#45](https://github.com/openebs/jiva/pull/45)
- Fixed an issue where volume would be marked as read-only if one of the three replicas returned error to IO. [openebs/jiva#56](https://github.com/openebs/jiva/pull/56)
- Fixed an issue where replica fails to register back with controller if attempt to register occurred before the controller cleared the replica's previous state. [openebs/jiva#56](https://github.com/openebs/jiva/pull/56)
- Fixed an issue where a volume with single replica would get stuck in read-only state once the replica was restarted. [openebs/jiva#45](https://github.com/openebs/jiva/pull/45)

### Limitations
- For OpenEBS volumes configured with more than 1 replica, at least more than half of replica's should be online for the Volume to allow Read and Write. In the upcoming releases, with cStor data engine, Volumes can be allow Read/Write when there is at least one replica in ready state.
- This release contains a preview support for cloning a OpenEBS Volume from a snapshot. This feature only supports single replica for a cloned volume, which is intended to be used for temporarily spinning up a new application pod for recovering lost data from previous snapshot.
- In the course of testing for different platforms, with a three node/replica openebs volume and shutting down of one of the three nodes, there was a intermittent case where one of the 2 remaining replica also had restarted.
- The openebs target (controller) pod depends on the Kubernetes node tolerations to reschedule the pod in the event of a node failure condition. For this feature to work, TaintNodesByCondition alpha feature should be enabled in the Kubernetes.   In scenario where openebs target(controller) is not rescheduled or is back to running with 120 seconds, the volume will get into read-only state and a manual intervention is required to make the volume as read-write.
- The current version of the OpenEBS volumes are not optimized for performance sensitive applications

### Notes for Contributors
- The code is now refactored to use the COBRA CLI
- The CLI - maya is now renamed to mayactl
- Snapshot functionality is implemented by extending the [kubernetes/external-storage](https://github.com/kubernetes-incubator/external-storage/tree/master/snapshot) snapshot provisioner and controller. This functionality is deployed via snapshot-operator pod deployed during OpenEBS installation. 
- [OpenEBS helm charts](https://github.com/openebs/openebs/tree/master/k8s/charts/openebs) are maintained only as a backup and will be deprecated in the future release. 
- Documentation content is now moved from [openebs/openebs](https://github.com/openebs/openebs) to [openebs/openebs-docs](https://github.com/openebs/openebs-docs)
- Disk management related functionality is moved from [openebs/maya](https://github.com/openebs/maya/tree/master/cmd/maya-agent) to [openebs/node-disk-manager](https://github.com/openebs/node-disk-manager)
- In future, some of the Application e2e tests will be moved from [openebs/openebs](https://github.com/openebs/openebs) to [openebs/litmus](https://github.com/openebs/litmus)


## Milestone 0.5 ( Status : Completed : Nov 29th 2017 )

### New Capabilities
- Storage Policy Enforcement Framework that allows DevOps teams to deploy a customized storage. Some policies supported are: 
  - Storage Policy - for using a custom Storage Engine like Jiva, 
  - Storage Policy - for exposing volume metrics in Prometheus format using a side-car to volume controller
  - Storage Policy - for defining Capacity
  - Storage Policy - for defining the persistent storage location like /var/openebs (default) or a directory mounted on EBS or GPD etc., 
- Extend OpenEBS API Server to expose volume snapshot api
- Support for deploying OpenEBS via helm charts
- Sample Prometheus configuration for collecting OpenEBS Volume Metrics
- Sample Grafana OpenEBS Volume Dashboard - using the prometheus Metrics
- Sample Deployment YAMLs and corresponding Storage Classes for different types of applications (_see below for detailed list_)
- Sample Deployment YAMLs for launching Kubernetes Dashboard for a preview of the changes done by OpenEBS Team to Kubernetes Dashboard (_see below for the PRs raised and merged_)
- Sample Deployment YAMLs for Prometheus and Grafana if they are not already part of your deployment
- Several Documentation and Code Re-factoring Changes for improving code quality

### Enhancements
- Support for defining storage policies as parameters on StorageClass (openebs/maya [#136](https://github.com/openebs/maya/pull/136) [#180](https://github.com/openebs/maya/pull/180) openebs/external-storage [#6](https://github.com/openebs/external-storage/pull/6))
- OpenEBS Volume Exporter (m-exporter) container is introduced that can be launched as a sidecar to the OpenEBS Volume Controller. (openebs/maya [#186](https://github.com/openebs/maya/pull/186) [#200](https://github.com/openebs/maya/pull/200))
- Support for storagepool policy, to allow users to specify the location (directory) to store the data (openebs/maya [192](https://github.com/openebs/maya/pull/192))
- Include additional metrics along with IOPS, Throughput, Latency, Block Size:
  - VolName, Uptime (openebs/jiva [#30](https://github.com/openebs/jiva/pull/30))
  - Total Capacity, Used Capacity (openebs/jiva [#29](https://github.com/openebs/jiva/pull/29))
- Added /metrics endpoint to OpenEBS Volume - controller and replica volumes, to gather volume control api stats (openebs/jiva [#17](https://github.com/openebs/jiva/pull/17))
- Extend openebs apiserver api to manage snapshots (openebs/maya [#164](https://github.com/openebs/maya/pull/164))
- openebs-provisioner to connect with m-apiserver via non-default namespace. (openebs/external-storage [#12](https://github.com/openebs/external-storage/pull/12))
- Optimize the container images for size (openebs/jiva [#24](https://github.com/openebs/jiva/pull/24) openebs/maya [#119](https://github.com/openebs/maya/pull/119))  
- Improve the logging mechanism for openebs-provisioner (openebs/external-storage [#10](https://github.com/openebs/external-storage/pull/10))
- OpenEBS Volume Controller and Replicas can scheduled on specific nodes using taints (openebs/maya [#106](https://github.com/openebs/maya/pull/106))

### Bugs Fixed
- OpenEBS volume fails to attach when the Capacity is provided as Gi (openebs/jiva [#32](https://github.com/openebs/jiva/pull/32))
- Jiva iSCSI target returns a negative "target portal group tag" upon discovery (openebs/jiva [#28](https://github.com/openebs/jiva/pull/28))
- Add resiliency to openebs-provisioner to handle intermittent issues with apiserver (openebs/external-storage [#7](https://github.com/openebs/external-storage/pull/7))


### Example Deployments YAMLs using OpenEBS
- MongoDB (openebs/openebs [#488](https://github.com/openebs/openebs/pull/488))
- Cassandra (openebs/openebs [#504](https://github.com/openebs/openebs/pull/504))
- MySQL Replication Cluster (openebs/openebs [#543](https://github.com/openebs/openebs/pull/543))
- Redis (openebs/openebs [#561](https://github.com/openebs/openebs/pull/561))
- Kafka (openebs/openebs [#610](https://github.com/openebs/openebs/pull/610))
- RabbitMQ (openebs/openebs [#662](https://github.com/openebs/openebs/pull/662))
- EFK (openebs/openebs [#682](https://github.com/openebs/openebs/pull/682))
- CockroachDB (openebs/openebs [#682](https://github.com/openebs/openebs/pull/682))
- Jenkins (openebs/openebs [#741](https://github.com/openebs/openebs/pull/741))
- MySQL Syncrhonous Replication Cluster using Galera (openebs/openebs [#803](https://github.com/openebs/openebs/pull/803))
- Crunchy Postgress (openebs/openebs [#895](https://github.com/openebs/openebs/pull/895))
- Couchbase (openebs/openebs [#901](https://github.com/openebs/openebs/pull/901)) 

### Kubernetes Dashboard/UI Updates
- Show PersistentVolumes created for a given StorageClass (kubernetes/dashboard [#2495](https://github.com/kubernetes/dashboard/pull/2495))
- Show PersistentVolumeClaims used by a Pod (kubernetes/dashboard [#2515](https://github.com/kubernetes/dashboard/pull/2515)) 
- Make the PVC, PV, StorageClass clickable from PVC and PV page ( kubernetes/dashboard [#2520](https://github.com/kubernetes/dashboard/pull/2520) [#2560](https://github.com/kubernetes/dashboard/pull/2560))


### CI Updates
- Include feature test to verify snapshot create-revert workflow (openebs/openebs [#859](https://github.com/openebs/openebs/pull/859))
- Include feature test to verify basic high-availability workflow (openebs/openebs [#868](https://github.com/openebs/openebs/pull/868))
- Include feature test to verify snapshot workflow for percona-mysql application (openebs/openebs [#885](https://github.com/openebs/openebs/pull/885))
- Run volume provisioning tests using minikube on openebs/maya code commits (openebs/maya [#142](https://github.com/openebs/maya/pull/142))
- MySQL Test Containers with automated replication cluster setup (openebs/test-storage [#21](https://github.com/openebs/test-storage/pull/21) [#22](https://github.com/openebs/test-storage/pull/22) openebs/openebs [#543](https://github.com/openebs/openebs/pull/543))
- Sysbench Test Container (openebs/test-storage [#25](https://github.com/openebs/test-storage/pull/25))
- Mechanism to avoid running deployment CI when commits are made to documentation (openebs/openebs [#889](https://github.com/openebs/openebs/pull/889))
- Improve the slack notifications based on Jenkins CI status (openebs/openebs [#603](https://github.com/openebs/openebs/pull/603))
- Improvise on the CI run time (openebs/openebs [#626](https://github.com/openebs/openebs/pull/626) [#779](https://github.com/openebs/openebs/pull/779))
- Make the contain tag on which CI must run configurable for Ansible playbook (openebs/openebs [#739](https://github.com/openebs/openebs/pull/739) [#905](https://github.com/openebs/openebs/pull/905))
- Few other incremental enhancement/bugfixes (openebs/openebs [#481](https://github.com/openebs/openebs/pull/481) [#598](https://github.com/openebs/openebs/pull/598) [#522](https://github.com/openebs/openebs/pull/522) [#623](https://github.com/openebs/openebs/pull/623) [#627](https://github.com/openebs/openebs/pull/627) [#629](https://github.com/openebs/openebs/pull/629) [#912](https://github.com/openebs/openebs/pull/912))

### Notes for contributors
- openebs/mayaserver has been deprecated and code migrated to openebs/maya (openebs/maya [#95](https://github.com/openebs/maya/pull/95))
- openebs/maya repository now hosts all the openebs native control plane components like m-apiserver, mayactl, m-exporter. The build and directory structures are accordingly modified. Please take a look at `openebs/maya/cmd/<component-name>` path for a starting point.
- openebs/maya now uses GO as build tool and dep for dependency management (openebs/maya [#96](https://github.com/openebs/maya/pull/96) )
- CLI is moving towards COBRA. All the new components use COBRA, mayactl except for the volume stats command, others now support COBRA CLI. In the next release, we look forward to move the remaining commands to COBRA CLI and converge on a single CLI framework. (openebs/maya [#388](https://github.com/openebs/openebs/issues/388))
- The OpenEBS control plane components are designed to be plugged into different COs. The components/framework is being refactored to make it easy to support additional COs in the future release. Some of these framework changes are warranting to remove the code dependent on the deprecated usage (primarily used by nomad). 
- `openebs/maya/cmd/maya-agent` was introduced to manage and automate the local storage functionality. This component is renamed to `openebs/maya/cmd/maya-nodebot` and is primarily intended to augment the functionality already provided by k8s local storage manager and node-exporter. (openebs/openebs [#194](https://github.com/openebs/openebs/issues/194))

### Missed Items / Limitations
- Integration with FluentD, Sysdig, Jaegaer etc., for better managebility
- API for Backup/Restore from S3
- Running in Azure K8s Clusters (not verified)

---
## Milestone 0.4 ( Status : Completed : Sept 28th 2017 )

### Scope
- Maya CLI Support for managing snapshots for OpenEBS Volumes
- Maya CLI Support for obtaining the capacity usage statistics from OpenEBS Volumes
- OpenEBS Volume - Dynamic Provisioner is merged into kubernetes-incubator/external-storage project. 
- OpenEBS Maya API Server uses the Kubernetes scheduler logic to place OpenEBS Volume Replicas on different nodes. 
- OpenEBS Maya API Server can be customized by providing ENV options through K8s YAML file for default replica count and jiva image to be used. 
- OpenEBS User Documentation is made avilable at https://docs.openebs.io/
- OpenEBS now supports deployment on AWS, along with previously supported Google Cloud and On-premise setups
- OpenEBS Vagrant boxes are upgraded to support Kubernetes version 1.7.5
- OpenEBS can now be deployed within a minikube setup

### CI Updates
- Support for on-premise Jenkins CI  for performing e2e tests
- iSCSI compliance tests are run as part of the CI
- CI can now be extended using a framework developer for running storage benchmark tests with vdbench or fio. 
- CI has been extended to run Percona Bench-marking tests on Kubernetes. 

### Missed Items / Limitations
- Support for integrating into Docker Swarm, Mesos
- Support for (non-hyper-converged) OpenEBS deployment. The maya cli options *(setup-omm, setup-osh, omm-status, osh-status)* to setup and manage dedicated OpenEBS setup have been removed.

### Notes for Contributors
- OpenEBS user documentation is being moved into openebs/openebs/documentation
- OpenEBS developer documentation is being added to openebs/openebs/contribute
- The deployment and e2e functionality will continue to be located in openebs/k8s and openebs/e2e respectively. 
- openebs/maya will act as a single repository for hosting differnt OpenEBS Storage Control plane (orchestration) components.
- New /metrics handlers are getting added to OpenEBS components to allow integration into tools like Prometheus.
- openebs/maya/cmd/maya-agent which will be deployed as a deamon-set running along-side kubelet is being developed. maya-agent will augument the kubelet with storage management functionality. 
- Another noteable change with this release is that the term VSM has been replaced with OpenEBS Volumes. 


## Milestone 0.3 ( Status : Completed : June 29th 2017 )

### Scope
- OpenEBS Hyper-converged with Kubernetes
- Usage documentation needs to be improved to provide a great user-experience.
- Implement CI for running automated storage high-availability tests. 
- Provide usage examples for running Percona/MySQL and ElastiSearch Apps on OpenEBS Storage

### Missed Items / Limitations
- Support for adding additional disks as block-data-stores
- Support for running on Fedora
- Example for running ElasticSearch on OpenEBS


### Implementation Notes

0.3 Release was focused around providing deeper integration between OpenEBS and Kubernetes CO (Container Orchestrator) and delivering milestones that align with the feedback coming directly from DevOps community in domains like Data Scientists, IT Infra Admins in Large Enterprises who deal with Persistent Workloads day-in and day out. 

Notable changes have been done in the following repositories:

[openebs/openebs](https://github.com/openebs/openebs) continues to keep its commitment to make it easier for DevOps community to use OpenEBS as well as to contribute confidently to the code. 
- K8s Operator yaml files for enabling OpenEBS with existing or new K8s clusters
- Ansible playbooks have been included to deploy and run different workloads
- Vagrant images for providing K8s 1.6 with Hyper-Converged and Dedicated OpenEBS deployment modes
- Include examples for running (customized) Jupyter Notebooks, Percona DB, Crunchy PostgreSQL 


[openebs/m-apiserver](https://github.com/openebs/mayaserver) in now aligned and integrated with concepts like PV, PVC, Storage Classes, RBAC that make is easy to use OpenEBS with K8s. 
- maya-apiserver has been containerized and can run as a service within the K8s Cluster. 
- k8s has been added as an Orchestration Provider (in addition to Nomad from Previous Release)
- maya-apiserver can launch VSMs using Pods and Pod Networking from K8s Cluster, using In-Cluster K8s Client. 
- K8s concepts like ClusterIP, Deployments and Replication controllers are used to provide highly available VSMs

[openebs/jiva](https://github.com/openebs/jiva)
- Enhance the storage controller capabilities w.r.t capacity and metadata management. 
- Enhance the usage statistics exposed by the controller
- High Availability now includes capabilities to use Qorum replica for maintaining data consistency and resiliency
- The code has been migrated to Jiva repository - from openebs/longhorn

[openebs/maya](https://github.com/openebs/maya) Maya CLI containerzied to be able to run from within a container. Also included in the m-apiserver pod. Includes enhancements to use vsm-create, vsm-stats commands. 

[openebs/openebs-k8s-provisioner](https://github.com/openebs/openebs-k8s-provisioner) A K8s Dynamic provisioner that is intended to be later merged into the kubernetes-incubator project, implements the dynamic Provision and Delete API for OpenEBS volumes. 

[openebs/test-storage](https://github.com/openebs/test-storage) continued to see increase in the test work-loads like jupyter, iometer and k8s-client pods. 

## Milestone 0.2 ( Status : Completed : Apr 8th 2017 )

### Scope
- Ability to consume OpenEBS storage from Kubernetes via Volume Plugin 
- Provide an easy option for users to deploy and use OpenEBS with Kuberentes
- (jiva) Enhance the storage capabilities - Snapshots, Backup/Restore to Amazon S3
- (maya) Enhance the maya cli with capabilities to monitor VSM status 

### Limitations
- For the Storage Containers, currently only host network option is enabled (Fixed in 0.3)
- The storage has been tested only on Ubuntu at the time of release.
- Only dedicated OpenEBS deployment mode has been tested (Fixed in 0.3)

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
