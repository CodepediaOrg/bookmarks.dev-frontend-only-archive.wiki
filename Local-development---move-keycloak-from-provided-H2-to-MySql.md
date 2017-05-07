Welcome to the bookmarks wiki!

## Export realms

See keycloak documentation - [Export and Import](https://keycloak.gitbooks.io/documentation/server_admin/topics/export-import.html)

```
$ KEYCLOAK_HOME/standalone.sh -Dkeycloak.migration.action=export -Dkeycloak.migration.provider=dir -Dkeycloak.migration.dir=exported_realms -Dkeycloak.migration.strategy=OVERWRITE_EXISTING
```
> `KEYCLOAK_HOME` is on my local machine `/opt/keycloak`

Verification
```
$ cd /opt/keycloak/bin/exported_realms/
$ ls -lrt
total 224
-rw-r--r--  1 ama  staff    893 May  7 10:52 master-users-0.json
-rw-r--r--  1 ama  staff  52293 May  7 10:52 master-realm.json
-rw-r--r--  1 ama  staff    993 May  7 10:52 codingpedia-users-0.json
-rw-r--r--  1 ama  staff  51778 May  7 10:52 codingpedia-realm.json
```
> **less* on the files to see what content they have

## Prepare MySql Schema

On local MySql Server create a new schema called `keycloak`:

```
CREATE SCHEMA `keycloak` DEFAULT CHARACTER SET utf8 ;
```

Add a new user `keycloak` with the password `keycloak` and grant all privileges for the `keycloak` schema created before.

## Setup MySql in Keycloak Server

### Configure MySql module 

```
$ mkdir -p /opt/keycloak/modules/system/layers/base/com/mysql/main
$ cd /opt/keycloak/modules/system/layers/base/com/mysql/main
$ wget -P ~/tmp/  https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-java-5.1.42.zip
$ unzip ~/tmp/mysql-connector-java-5.1.42.zip -d ~/tmp
$ cp ~/tmp/mysql-connector-java-5.1.42/mysql-connector-java-5.1.42-bin.jar .
$ vim module.xml 
```
Add the following content to the `module.xml` file:

```
<module xmlns="urn:jboss:module:1.3" name="com.mysql">
 <resources>
  <resource-root path="mysql-connector-java-5.1.42-bin.jar" />
 </resources>
 <dependencies>
  <module name="javax.api"/>
  <module name="javax.transaction.api"/>
 </dependencies>
</module>
```

### Configure `standalone.xml`

Replace the KeycloakDS and add the mysql driver

Before:
```
<datasource jndi-name="java:jboss/datasources/KeycloakDS" pool-name="KeycloakDS" enabled="true" use-java-context="true">
    <connection-url>jdbc:h2:${jboss.server.data.dir}/keycloak;AUTO_SERVER=TRUE</connection-url>
    <driver>h2</driver>
    <security>
        <user-name>sa</user-name>
        <password>sa</password>
    </security>
</datasource>
```

After
```
<subsystem xmlns="urn:jboss:domain:datasources:4.0">
  <datasources>
      <datasource jndi-name="java:/jboss/datasources/KeycloakDS" pool-name="KeycloakDS" enabled="true">
          <connection-url>jdbc:mysql://localhost:3306/keycloak?useSSL=false</connection-url>
          <driver>mysql</driver>
          <pool>
              <min-pool-size>5</min-pool-size>
              <max-pool-size>15</max-pool-size>
          </pool>
          <security>
              <user-name>keycloak</user-name>
              <password>keycloak</password>
          </security>
          <validation>
              <valid-connection-checker class-name="org.jboss.jca.adapters.jdbc.extensions.mysql.MySQLValidConnectionChecker"/>
              <validate-on-match>true</validate-on-match>
              <exception-sorter class-name="org.jboss.jca.adapters.jdbc.extensions.mysql.MySQLExceptionSorter"/>
          </validation>
      </datasource>
      <drivers>
          <driver name="mysql" module="com.mysql">
              <driver-class>com.mysql.jdbc.Driver</driver-class>
          </driver>
      </drivers>
  </datasources>
</subsystem>
```

## Import realms

```
$ KEYCLOAK_HOME/standalone.sh -Dkeycloak.migration.action=import -Dkeycloak.migration.provider=dir -Dkeycloak.migration.dir=exported_realms -Dkeycloak.migration.strategy=OVERWRITE_EXISTING
```

Keycloak started successfully and the database has been migrated.

Quick checkups:
* login in the [admin console](http://localhost:8380/auth/admin/) with the configured `admin/admin1` user
* **codingpedia** is present and configured as before (clients etc.)
* login to codingmarks application locally [http://localhost:4200](http://localhost:4200)