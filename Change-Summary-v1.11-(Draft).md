---

**Announcement: Community support for OpenEBS via slack is migrating to Kubernetes slack - #openebs channel.**

In the interest of neutral governance for CNCF project OpenEBS, the OpenEBS community support via slack is being migrated from `openebs-community` slack (which is a free version with limited support for message retention) to the following premium OpenEBS channels on [Kubernetes Slack](https://slack.k8s.io) owned by CNCF.
 
- [#openebs](https://kubernetes.slack.com/messages/openebs/) channel for user discussions
- [#openebs-dev](https://kubernetes.slack.com/messages/openebs-dev/) for contributor discussions

The `#openebs-users` channel will be marked as read-only by _June 30th_. More details about this migration can be found [here](https://github.com/openebs/openebs/issues/3053).

The `openebs-community` channel is also home for many vendors that are offering free and commercial support/products on top of OpenEBS. These vendors are requested to create their own public channels and the information about those channels can be communicated via the OpenEBS website by raising an issue/pr to https://github.com/openebs/website. 

For instance, MayaData has created a `#kubera` channel to provide free support for users on OpenEBS and Director.

---
 

New Features
- [openebs-docs]  chore(slack): update slack links to k8s/cncf slack (#814) (559b0a9) (@kmova)
- [website]  Update slack link to K8s slack in community page (aa8a879) (@isamrish)
- [openebs]  Add backup usecase for home user to adopters.md (eb338a1) (@kmova)
- [openebs]  adding Optoro to the Adopters (ad683a9) (@zadunn)
- [openebs]  Update adopters/users/meyskens/README.md (84e6bfb) (@kmova)
- [charts]  chore(build): rename directory stable to charts (860e63d) (@kmova)
- [charts]  chore(repo): move scripts and YAMLs to gh-pages (9a7bc1d) (@kmova)
- [charts]  feat(build): add helm releaser github action to manage chart releases (1922ede) (@prateekpandey14)

Alpha Features
- [velero-plugin]  feat(restore): add support for restore of csi volumes (#93) (aae7aa7) (@sonasingh46)
- [velero-plugin]  support for cstor csi volume backup (#91) (722587f) (@mynktl)
- [cstor-operators]  chore(api-update): add backup and restore api dependencies (#86) (1835de3) (@sonasingh46)
- [cstor-operators]  feat(backup-controller): add suport for backup controller (#88) (6931d8f) (@mittachaitu)
- [cstor-operators]  feat(REST, CVC): add a support for rest service in CVC Operator (#83) (0177387) (@mittachaitu)
- [cstor-operators]  feat(restore-controller): add suport for restore controller (#87) (117c373) (@sonasingh46)
- [cstor-operators]  fix(restore_controller): use the latest env for cspi uid (#92) (99b897c) (@sonasingh46)
- [api]  feat(backup, restore): add backup and restore APIs (#51) (522f45d) (@mittachaitu)
- [api]  fix(backup, restore): add backup and restore resources into known schemas (#52) (2b7d2bd) (@mittachaitu)
- [cstor-operators]  refact(cspc): add migration support for spc to cspc (#79) (c828979) (@mynktl)
- [cstor-operators]  refact(cvc-operator): update cvc controller for migration (#89) (e910338) (@mynktl)
- [api]  feat(migrate): add migration related keys (#50) (e5ad188) (@mynktl)
- [upgrade]  feat(migrate): add support for cstor volume migration (#9) (09aa7fc) (@mynktl)
- [upgrade]  feat(migrate): add support for spc to cspc migration (#4) (cac3155) (@mynktl)
- [upgrade]  feat(migration): add snapshot migration support for cstor (#10) (407cabe) (@mynktl)
- [upgrade]  feat(upgrade): add cstor csi volume upgrade (#3) (0e1ea04) (@mynktl)
- [upgrade]  refact(upgrade): add control plane checks in pre-upgrade (#8) (5bc11fa) (@mynktl)
- [maya]  feat(build): Automating localpv provisioner build for ppc64le (7160256) (@Pensu)
- [linux-utils]  feat(build): Adding ppc64le build for linux-utils (0ca31bd) (@Pensu)
- [zfs-localpv]  chore(doc): add contributing checkout list (#138) (3078612) (@Icedroid)
- [zfs-localpv]  chore(go-lint): fix golint warning (#133) (f5ae3ff) (@Icedroid)
- [zfs-localpv]  feat(beta): adding v1 CRD for ZFS-LocalPV (472fd60) (@pawanpraka1)
- [zfs-localpv]  feat(beta): autogen code for v1 CRDs (1e23607) (@pawanpraka1)
- [zfs-localpv]  feat(centos): adding operator yaml for centos7 and centos8 (e558bb5) (@pawanpraka1)
- [zfs-localpv]  feat(mount): moving to legacy mount (639ead4) (@pawanpraka1)
- [zfs-localpv]  feat(zfspv): pvc should be bound only if volume has been created. (25d1f1a) (@pawanpraka1)
- [zfs-localpv]  fix(pvc): fixing stale ZFSVolume CR issue when deleting pending PVC (45015bf) (@pawanpraka1)
- [zfs-localpv]  feat(print): removing unnecessary printer columns (d47ec3b) (@pawanpraka1)
- [zfs-localpv]  feat(usage): include pvc name in volume events (b08a1e2) (@pawanpraka1)
- [zfs-localpv]  fix(readonly): honouring readonly flag. (42ed7d8) (@pawanpraka1)
- [zfs-localpv]  make character case for keys in parameters map irrelevant, fixing #143 (377b881) (@cruwe)
- [rawfile-localpv]  chore(docs): add contributor guidelines (fd7db09) (@kmova)
- [rawfile-localpv]  Expose inode-related metrics (be2cd1b) (@SeMeKh)
- [rawfile-localpv]  Fix typo (0ab1e39) (@SeMeKh)
- [rawfile-localpv]  Implement `STAGE_UNSTAGE_VOLUME` capability (b2c4b77) (@SeMeKh)
- [rawfile-localpv]  Pin base image version (f557aef) (@SeMeKh)
- [rawfile-localpv]  Publish under Apache License 2.0 (5397774) (@SeMeKh)
- [rawfile-localpv]  Push official images to dockerhub (a51305e) (@SeMeKh)
- [rawfile-localpv]  Rewrite: Change the way we're exposing volume metrics (8e5cb5d) (@SeMeKh)
- [rawfile-localpv]  Support online volume expansion (d1c0d49) (@SeMeKh)
- [rawfile-localpv]  Use immutable tags for running tasks (46bd356) (@SeMeKh)
- [rawfile-localpv]  Use slim base image to reduce the resulting image size (523ccd5) (@SeMeKh)

Enhancements
- [istgt]  refactor(build): download libcstor from forked arg (#336) (c930744) (@kmova)
- [maya]  changes to support migration to go modules (e5b940c) (@vaniisgh)
- [maya]  update developer docs to use gomod (c1befaa) (@vaniisgh)
- [node-disk-manager]  Migrating to go modules (7c86c6d) (@harshthakur9030)
- [zfs-localpv]  feat(modules): migrate to go modules and bump go version 1.14.4 (fa76b34) (@prateekpandey14)
- [maya]  chore(Makefile): remove cspc,cvc,cspi based controllers build target (9ad434f) (@prateekpandey14)
- [maya]  Enhance(webhook): add skip validations checks via annotations (f8dc554) (@prateekpandey14)
- [maya]  feat(usage): include pvc name in volume events (1d033a1) (@kmova)
- [node-disk-manager]  feat(probe): add a new probe to check if device is in use (#430) (8c92bc6) (@akhilerm)
- [node-disk-manager]  style(crd): add FSType into kubectl output (#435) (#438) (7294b57) (@harshthakur9030)
- [node-disk-manager]  feat(crd): delete disk crd as part of installation (597e688) (@akhilerm)
- [charts]  Add support for configurable filterconfigs.state. (2a36e51) (@fukuta-tatsuya-intec)
- [charts]  [stable/openebs] Add rbd to exclusions (#111) (8b89ff4) (@GTB3NW)

Bug Fixes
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
- [charts]  fix: m-apiserver image now points to arm64 repo (6bc2f96) (@radicand)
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

