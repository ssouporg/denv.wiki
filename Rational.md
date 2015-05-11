Docker makes single container applications easily manageable: we can keep multiple versions of the same application (with image tags), we can run as many copies of a given application version as we want, and we can easily clone a running application (by committing it to a new image and starting a new container from the new image).

The same is not true for multicontainer applications.

The following use cases motivated me to create this tool:
- a specific version of an application needs to be instantiated for bug retrospective analysis and/or for demo purpose. All the correct dependencies need to be instantiated and in the correct order, which may be tedious to do manually for complex applications. 
- a new fresh environment needs to be instantiated by the application test suite every time the tests are run. The environment must be removed once the tests end.

The goal with Denv is to provide an easy way to run and manage multiple instances and versions of the same single or multiprocess application, and to support the common use cases. 
For example, the implementation of pipelines may be considered in the future to support the continuous delivery use case.
