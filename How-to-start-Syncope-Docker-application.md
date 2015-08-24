## Prerequisites

This Syncope dokcer project is only an example on how to use docker to have a running Apache Syncope application.
We are working to improve the project in order to use `docker-compose` or syncope installation from `deb` packages and other docker features.

To build your first syncope docker image you have to provide to the application thw two syncope wars needed: syncope-core.war and syncope-console.war.
To generate this two wars please follow the guide here: [Run Syncope in real environments](https://cwiki.apache.org/confluence/display/SYNCOPE/Run+Syncope+in+real+environments)
You have to set conf.directory, bundles.directory and log.directory to `/app/syncope/`, here is the maven build command to use:

``
mvn clean package -Dconf.directory=/opt/syncope/conf -Dbundles.directory=/opt/syncope/bundles -Dlog.directory=/opt/syncope/log
``

Then place the two wars in the same directory of Dockerfile. In this project is **syncope-docker** directory.

## How to run the application

To build docker image from `Dockerfile` in the project (it is the core of docker build process) run:

``
cd syncope-docker;
docker build -t syncope-docker .
``

Once the process has finished you can run a container starting from docker images this way:

``
docker run --name syncope-docker -d -p 9080:8080 syncope-docker
``

If you want to see also logs of the application (recommended):

``
docker run --name syncope-docker -d -p 9080:8080 syncope-docker; docker logs -f syncope-docker
``

with `-d` option you can let the app start in daemon mode. If you want an interactive mode run:

``
docker run --name syncope-docker -p 9080:8080 -it syncope-docker
``

to check that container is running:
``
docker ps
``

to manage the container run:
``
docker [start|restart|stop] syncope-docker
``

to open a bash on the running container (very useful):
``
docker exec -it syncope-docker bash
``

**Notes**: it is important to have all needed files in the same directory of the Dockerfile during container build.

## How to export/import Docker images

To export your Apache Syncope docker image run:

``
docker save syncope-docker > /tmp/syncope-docker.tar
``

You can also compress this image to reduce its size, gzip is very powerful with this image.

to import Apache Syncope docker image:

``
docker load < /tmp/syncope-docker.tar
``