## Milestone 0.9 ( Status : In Progress )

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
