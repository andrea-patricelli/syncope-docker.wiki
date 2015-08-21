# Prerequisites

This Syncope dokcer project is only an example on how to use docker to have a running Apache Syncope application.
We are working to improve the project in order to use `docker-compose` or syncope installation from `deb` packages and other docker features.

To build your first syncope docker image you have to provide to the application thw two syncope wars needed: syncope-core.war and syncope-console.war.
To generate this two wars please follow the guide here: [Run Syncope in real environments](https://cwiki.apache.org/confluence/display/SYNCOPE/Run+Syncope+in+real+environments)
You have to set conf.directory, bundles.directory and log.directory to `/app/syncope/`, here is the maven build command to use:

`mvn clean package -Dconf.directory=/opt/syncope/conf -Dbundles.directory=/opt/syncope/bundles -Dlog.directory=/opt/syncope/log`

