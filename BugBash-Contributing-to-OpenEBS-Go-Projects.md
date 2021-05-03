# Contributing to OpenEBS Go Projects

OpenEBS uses the standard GitHub pull requests process to review and accept contributions. This guide will walk you through the steps to contribute towards Go projects. 


* If you are a first-time contributor, please see [Steps to Contribute](#steps-to-contribute).
* If you have documentation improvement ideas, go ahead and create a pull request. See [Pull Request checklist](#pull-request-checklist).
* If you would like to make code contributions, please start with [Setting up the Development Environment](#setting-up-your-development-environment).
* If you would like to work on something more involved, please connect with the OpenEBS Contributors. See [OpenEBS Community](https://github.com/openebs/openebs/tree/master/community).

## Steps to Contribute

OpenEBS is an Apache 2.0 Licensed project and all your commits should be signed with the Developer Certificate of Origin. See [Sign your work](#sign-your-work).

* Find an issue to work on from the [BugBash](https://bugbash.muse.dev/bug-list) tagged issue. The issues are available across multiple repos: 
  - Node Disk Manager: https://console.muse.dev/result/openebs/node-disk-manager/01F4SAV7CP1Z8MPSPSX2DTX4TV
  - Dynamic Local PV: https://console.muse.dev/result/openebs/dynamic-localpv-provisioner/01F4SAXA30FP25QXZ5VPFEH78J
  - OpenEBS API: https://console.muse.dev/result/openebs/api/01F4SAXKQQCSNX18404R1QFG1Z
  - cStor Operators: https://console.muse.dev/result/openebs/cstor-operators/01F4SAXY2P9FCC61FXWB5WD0DF
  - Jiva Operators: https://console.muse.dev/result/openebs/jiva-operator/01F4SAY9YM7N73A0JGQC6ZT894
  - CSI Library: https://console.muse.dev/result/openebs/lib-csi/01F4SAYK5T5EYAFRV7G6VQ2KM4
  - ZFS Local PV: https://console.muse.dev/result/openebs/zfs-localpv/01F4SAYWYZ0V1Z5TF71JY9HSCP
  - Velero Plugin: https://console.muse.dev/result/openebs/velero-plugin/01F4SAZ5DB5DJHJES2Y6K78NR3
* Claim your issue by commenting on your intent to work on it to avoid duplication of efforts. Post the messages in the [#bugbash channel in CNCF slack](https://app.slack.com/client/T08PSQ7BQ/C01KYSPB56H/details/top). 
* Fork the repository on GitHub.
  - Node Disk Manager: https://github.com/openebs/node-disk-manager/
  - Dynamic Local PV: https://github.com/openebs/dynamic-localpv-provisioner/
  - OpenEBS API: https://github.com/openebs/api/
  - cStor Operators: https://github.com/openebs/cstor-operators/
  - Jiva Operators: https://github.com/openebs/jiva-operator/
  - CSI Library: https://github.com/openebs/lib-csi/
  - ZFS Local PV: https://github.com/openebs/zfs-localpv/
  - Velero Plugin: https://github.com/openebs/velero-plugin/
* Create a branch from where you want to base your work (usually master or develop or main).
* Make your changes. If you are working on code contributions, please see [Setting up the Development Environment](#setting-up-your-development-environment).
* Relevant coding style guidelines are the [Go Code Review Comments](https://code.google.com/p/go-wiki/wiki/CodeReviewComments) and the _Formatting and style_ section of Peter Bourgon's [Go: Best Practices for Production Environments](http://peter.bourgon.org/go-in-production/#formatting-and-style).
* Commit your changes by making sure the commit messages convey the need and notes about the commit.
* [Push your changes](#raise-a-pr) to the branch in your fork of the repository.
* Submit a pull request to the original repository. See [Pull Request checklist](#pull-request-checklist).

## Pull Request Checklist

* Rebase to the current master branch before submitting your pull request.
* Commits should be as small as possible. Each commit should follow the checklist below:
  - For code changes, add tests relevant to the fixed bug or new feature.
  - Pass the compile and tests - includes spell checks, formatting, etc.
  - Commit header (first line) should convey what changed.
  - Commit body should include details such as why the changes are required and how the proposed changes.
  - DCO Signed.
* If your PR is not getting reviewed or you need a specific person to review it, please reach out to the OpenEBS Contributors. See [OpenEBS Community](https://github.com/openebs/openebs/tree/master/community).

## Sign your work

We use the Developer Certificate of Origin (DCO) as an additional safeguard for the OpenEBS project. This is a well-established and widely used mechanism to assure that contributors have confirmed their right to license their contribution under the project's license. Please read [dcofile](https://github.com/openebs/openebs/blob/master/contribute/developer-certificate-of-origin). If you can certify it, then just add a line to every git commit message:

````
  Signed-off-by: Random J Developer <random@developer.example.org>
````

Use your real name (sorry, no pseudonyms or anonymous contributions). The email id should match the email id provided in your GitHub profile.
If you set your `user.name` and `user.email` in git config, you can sign your commit automatically with `git commit -s`.

You can also use git [aliases](https://git-scm.com/book/tr/v2/Git-Basics-Git-Aliases) like `git config --global alias.ci 'commit -s'`. Now you can commit with `git ci` and the commit will be signed.

## Setting up your Development Environment

This project is implemented using Go and uses the standard golang tools for development and build. In addition, this project heavily relies on Docker and Kubernetes. It is expected that the contributors:
-   are familiar with working with Go;

### Prerequisites

-   You have Go 1.13+ installed on your localhost/development machine.
-   Requires *curl* to be installed on your build machine. 

### Fork in the cloud
Replace `[repo-name]` in the following commands with the repository that you have selected to fix the issue on. 
1. Visit https://github.com/openebs/[repo-name].
2. Click `Fork` button (top right) to establish a cloud-based fork.

### Clone fork to local host

Replace `[repo-name]` in the following commands with the repository that you have selected to fix the issue on. 

Create your clone:

```
# Note: Here $user is your GitHub profile name
cd $GOPATH/src/github.com/$user
git clone https://github.com/$user/[repo-name].git

# Configure remote upstream
cd $GOPATH/src/github.com/$user/[repo-name]
git remote add upstream https://github.com/openebs/[repo-name].git

# Never push to upstream master
git remote set-url --push upstream no_push

# Confirm that your remotes make sense
git remote -v
```

### Make your changes and build them

```
cd $GOPATH/src/github.com/$user/[repo-name]
make test
```

### Raise a PR

Commit your changes using the DCO Sign-off. 

```
cd $GOPATH/src/github.com/$user/[repo-name]
git status
git add .
git commit -s 
git push
```

Visit https://github.com/openebs/[repo-name], to create a [new pull request](#pull-request-checklist). 

