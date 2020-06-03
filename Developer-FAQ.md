
### Should `Go` dependencies be checked in to repositories?

For the OpenEBS repositories, go dependencies are vendored. 

As the repositories grow in size, it is inevitable to think about optimizing the number of files checked into a repository. One of the questions that comes up frequently is whether go dependencies should be vendored. The reason for vendoring is to protect against the dependent repositories being deleted or moved by the respective maintainers. And to avoid flaky builds due to inability to download the dependencies during a critical patch release. 