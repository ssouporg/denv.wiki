Docker makes single container applications easily manageable: we can keep multiple versions of the same application (with image tags), we can run as many copies of a given application version as we want, and we can easily clone a running application (by committing it to a new image and starting a new container from the new image).

The same is not true for multicontainer applications.

The following use cases motivated me to create this tool:
- a specific version of an application needs to be instantiated for bug retrospective analysis and/or for demo purpose. All the correct dependencies need to be instantiated and in the correct order, which may be tedious to do manually for complex applications. 
- a new fresh environment needs to be instantiated by the application test suite every time the tests are run. The environment must be removed once the tests end.

Fig/Docker Compose offers a way to define the structure of a multicontainer application in a declarative way, and to manage it from the command line. This is very nice, but I missed a way to manage the creation/monitoring of the application remotely via an API, and to have the configuration and runtime state somehow stored in the server.
