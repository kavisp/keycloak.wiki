Postgres version : 9.6.3

### Important links
[https://keycloak.gitbooks.io/documentation/server_installation/topics/database.html](https://keycloak.gitbooks.io/documentation/server_installation/topics/database.html)

[https://docs.jboss.org/author/display/WFLY10/DataSource+configuration](https://docs.jboss.org/author/display/WFLY10/DataSource+configuration)

### Packaging JDBC jar
Before start, package the jdbc jars into a module and install it into the server. Within the …​/modules/ directory of your Keycloak distribution, you need to create a directory structure to hold your module definition. The convention is use the Java package name of the JDBC driver for the name of the directory structure. For PostgreSQL, create the directory **org/postgresql/main**. Copy your database driver JAR into this directory and create an empty module.xml file within it too.
As of now driver version copied is **postgresql-9.4.1212.jar**

A sample module.xml file has been added to [gist](https://gist.githubusercontent.com/kavisp/41d769bb2a81a76ac05a214867a055cd/raw/8f42a1e89acdd770b795e2b9b7177a66ab59946b/module.xml)

### Declare and load JDBC driver
Following changes are done for standalone mode of keycloak server. 
Modify standalone/configuration/standalone.xml to declare the newly added database driver. A sample standalone.xml is attached in this [standalone.xml](https://gist.github.com/kavisp/0e9e19e927088ade9d3f5c5c6553f7ab)