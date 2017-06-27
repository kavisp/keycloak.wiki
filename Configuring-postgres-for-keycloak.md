Postgres version : 9.6.3

### Important links
[https://keycloak.gitbooks.io/documentation/server_installation/topics/database.html](https://keycloak.gitbooks.io/documentation/server_installation/topics/database.html)

[https://docs.jboss.org/author/display/WFLY10/DataSource+configuration](https://docs.jboss.org/author/display/WFLY10/DataSource+configuration)

### Packaging JDBC jar
Before start, package the jdbc jars into a module and install it into the server. Within the …​/modules/ directory of your Keycloak distribution, you need to create a directory structure to hold your module definition. The convention is use the Java package name of the JDBC driver for the name of the directory structure. For PostgreSQL, create the directory **org/postgresql/main**. Copy your database driver JAR into this directory and create an empty module.xml file within it too.
As of now driver version copied is **postgresql-9.4.1212.jar**

View sample [module.xml](https://gist.github.com/kavisp/41d769bb2a81a76ac05a214867a055cd)

### Declare and load JDBC driver
Following changes are done for standalone mode of keycloak server. 
Modify standalone/configuration/standalone.xml to declare the newly added database driver. A sample standalone.xml is attached in this [standalone.xml](https://gist.github.com/kavisp/0e9e19e927088ade9d3f5c5c6553f7ab)

### Modify keycloak datasource
Add datasource for the newly configured database driver. Search for postgresql in attached [standalone.xml](https://gist.github.com/kavisp/0e9e19e927088ade9d3f5c5c6553f7ab)

### Database configurations
For possible db configuration properties, have a look at this [link](https://keycloak.gitbooks.io/documentation/server_installation/topics/database/hibernate.html)
