## Status: Completed ( 10-Sept-2019 )

### New Capabilities

- CSI Driver for cStor Volumes (currently in Alpha) has added support for resizing and volume expansion feature. For further details, please refer to the [documentation](https://github.com/openebs/csi/blob/master/README.md).
  
  Note: The CSI Driver works with the new cStor Schema and also will require some of the alpha features on the K8s cluster to be enabled.

- The new version of cStor Schema has been introduced to address the user feedback in terms of ease of use for cStor provisioning as well as to make a way in the schema to perform Day 2 Operations using GitOps. The public design proposal is available [here](https://github.com/openebs/openebs/blob/master/contribute/design/1.x/cstor-operator/doc.md). Note that existing StoragePoolClaim pools will continue to function as-is and users need not migrate yet to the new schema. 

  Note: We recommend users to try out the new schema on greenfield clusters to provide feedback. 

  The new cStor Pool provisioning introduces the following:
  - Support for a new CRDs called `CStorPoolCluster (CSPC)` and `CStorPoolInstance(CSPI)` which are enhanced versions of current SPC and CSP respectively. The CSPC are defined within a namespace.
  - Support for cStor pool expansion and deletion are supported via CSPC. An admin/user should make changes/specify intent to the CSPC YAML to carry out the operations and it will be validated by admission webhook server for CSPC create and update.
  - In supporting this new schema, the cstor-operator functionality has been separated from the maya-apiserver and will be executed in its deployment.

### Enhancements

- Enhanced Jiva internal snapshot deletion when a number of internal snapshots are more than 10. The deletion happens automatically one by one. _Note: Since snapshot deletion involves merging of data from its child to itself, so this may impact the ongoing IOs._  https://github.com/openebs/jiva/pull/236
- Enhanced velero-plugin to support backup/restore for OpenEBS installed in a different namespace other than `openebs` namespace. You can also optionally provide `openebs` installation namespace in `VolumeSnapshotLocation` spec with parameter `spec.config.namespace`. https://github.com/openebs/velero-plugin/pull/36
- Enhanced NDM to include NodeAttributes like hostname, node name (name in the Kubernetes node resource) in BD and BDC. https://github.com/openebs/maya/pull/1408, https://github.com/openebs/node-disk-manager/pull/298, https://github.com/openebs/node-disk-manager/pull/296
- Enhanced BlockDevice CRD by adding node name to the printer column. This feature will get the name of the node to which the BD is attached while performing `kubectl get bd -n <openebs_installed_namespace>`. https://github.com/openebs/node-disk-manager/pull/300
- Added support for customization of default hostpath used in Jiva and Local PV default storage classes. This feature will allow users to customize the default path by passing in an ENV variable to the API Server. https://github.com/openebs/maya/pull/1433
  
  The following ENV variables need to be added to maya-apiserver deployment spec.
  ```
  OPENEBS_IO_JIVA_POOL_DIR
  OPENEBS_IO_LOCALPV_HOSTPATH_DIR
  ```
- Enhanced the maya-apiserver installer to skip re-apply of default SPC and SC resources if they were already installed by older version(s) of maya or prior to maya-apiserver restart(s). https://github.com/openebs/maya/pull/1412


### Major Bug Fixes
- Fixes a bug in cStor pool when cStor Storage Pool management creates pool if pool import failed when a disk is not accessible momentarily just at the time of import. cStor storage pool will be in the pending state when this scenario occurs. This PR will fix cStor pool creation by looking on `Status.Phase` as `Init` or `PoolCreationFailed` to create the pool. If `Status.Phase` is any other string, cStor Storage Pool management will try to import the pool. This can cause impact to the current workflow of Ephemeral disks, which works as of now, as NDM can't detect it as different disk and recognizes as the previous disk. https://github.com/openebs/maya/pull/1401 
- Fixes a bug in snapshot controller where snapshot operation is not throwing any error for invalid `cas-type`. This fix will add `cas-type` validation before triggering the snapshot operations. The valid `cas-type` are cStor and Jiva. https://github.com/openebs/external-storage/pull/100
- Fixes the bug where more than required BlockDevicesClaims are created for requested SPC in auto pool method. https://github.com/openebs/maya/pull/1388
- Fixed an issue where Local PV failed to provision in clusters where `nodename` and `hostname` are different. https://github.com/openebs/maya/pull/1414, https://github.com/openebs/maya/pull/1417
- Fixes an issue in Jiva where Jiva Replicas failed to schedule on Nodes where `hostname` is not the same as `nodename`. The fix will set nodeSelector in deployment and clean-up job after converting the nodename into hostname. https://github.com/openebs/maya/pull/1392, https://github.com/openebs/maya/pull/1389
- Fixes a bug in NDM where all devices on a node were getting excluded when `os-disk-exclude-filter` failed to find the device where OS is installed. https://github.com/openebs/node-disk-manager/pull/304
- Fixes a bug during a cleanup operation performed on BlockDevice and clean up job is not getting canceled when the state of BlockDevice is changed from `Active` to other states. The fix will ensure the cleanup jobs are started only on Active BDs and the cleanup job will be canceled when the BlockDevice state has changed during the cleanup operation and BlockDevice state will remain unchanged.https://github.com/openebs/node-disk-manager/pull/295 
- Fixes a bug in NDM where cleanup jobs remain in pending state in Openshift cluster. The fix will add service account to cleanup jobs, so that clean-up job pods acquire privileged access to perform the action.https://github.com/openebs/node-disk-manager/pull/293


