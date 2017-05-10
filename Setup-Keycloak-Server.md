## Setup Keycloak
This wiki pages guides you on how to prepare the Keycloak Server.

## Installing and Booting
This initial part walks you through booting up the server in standalone mode, setting up the initial admin user, and logging into the Keycloak admin console.

### Installing Distribution Files

Go to [Keycloak Downloads Page](http://www.keycloak.org/downloads.html). The latest **Server** version is listed there. We will be using version _3.1.0.Final_, which can be found also under [Downloads Archive](http://www.keycloak.org/downloads-archive.html). The Keycloak Server is contained in one distribution file 

* 'keycloak-3.1.0.Final.[zip|tar.gz]'

The 'keycloak-3.1.0.Final.[zip|tar.gz]' file is the server only distribution.  It contains nothing other than the scripts and binaries to run the Keycloak server.

To unpack these files run the `unzip` or `gunzip` and `tar` utilities. I'll be using the `zip` file. Download it to the `/opt` directory, `unzip` it and create a symbolic link. It will be very helpful when updating Keycloak

```
$ cd /opt
$ sudo wget https://downloads.jboss.org/keycloak/3.1.0.Final/keycloak-3.1.0.Final.zip
$ sudo unzip keycloak-3.1.0.Final.zip
$ sudo ln -s keycloak-3.1.0.Final/ keycloak
``` 
> If you have the right permissions you don't need to use explicitly [`sudo`](https://en.wikipedia.org/wiki/Sudo)

> On macOS you can use [homebrew](https://brew.sh/) to install `wget`: `$ brew install wget` 

### Booting the Server

To boot the Keycloak server, go to the _bin/_ directory of the server distribution.

Standalone Boot Scripts

![Standalone Boot Files](https://github.com/keycloak/keycloak-documentation/blob/master/getting_started/keycloak-images/standalone-boot-files.png)

To boot the server:

#### Linux/Unix

```
$ .../bin/standalone.sh
```

#### Windows

```
> ...\bin\standalone.bat
```

### Creating the Admin Account

After the server boots, open your browser and go to the [http://localhost:8080/auth](http://localhost:8080/auth) URL. The page should look like this:

![Initial welcome page](https://github.com/keycloak/keycloak-documentation/blob/master/getting_started/keycloak-images/initial-welcome-page.png)

Keycloak does not have a configured admin account by default. You must create one on the Welcome page.
This account will allow you to create an admin that can log into the _master_ realm's administration console so that
you can start creating realms and users and registering applications to be secured by Keycloak.

>  You can only create an initial admin user on the Welcome Page if you connect using `localhost`. This is a security precaution. You can also create the initial admin user at the command line with the `add-user-keycloak.sh` script. For more details see [Server Installation and Configuration](https://keycloak.gitbooks.io/documentation/content/server_installation/index.html) and [Server Administration](https://keycloak.gitbooks.io/documentation/content/server_admin/index.html).

### Logging in to the Admin Console

After you create the initial admin account, you can log in to the Admin Console by completing the following steps:

. At the bottom of the Welcome page click the _Administration Console_ link.
Alternatively you can go to the console URL directly at http://localhost:8080/auth/admin/
+

Login Page

![Initial login page](https://github.com/keycloak/keycloak-documentation/blob/master/getting_started/keycloak-images/login-page.png)

Type the username and password you created on the Welcome page. The Keycloak Admin Console page opens.

Admin Console

![Admin Console](https://github.com/keycloak/keycloak-documentation/blob/master/getting_started/keycloak-images/admin-console.png)

> If you are curious about a certain feature, button, or field within the Admin Console, hover your mouse
      over the question mark `?` icon.  This will pop up tooltip text to describe the area of the console you are interested in.
      The image above shows the tooltip in action.





## Update Keycloak
This guide provides instructions for Keycloak Update from version 2.5.5.Final to 3.1.0.Final. It is based on the official recommendation - [Migration from older versions](https://keycloak.gitbooks.io/documentation/server_admin/topics/MigrationFromOlderVersions.html), tailored for the project's needs.

## Backup the database
I use the `mysqldump` utility with `alias`:
```
alias mysql-backup-keycloak-local='mysqldump keycloak -u keycloak -p keycloak -h 127.0.0.1 --port 3306 --single-transaction > ~/backup/db/keycloak_db_local_$(date "+%Y-%m-%d_%H:%M").sql'
```

```
$ mysql-backup-keycloak-local
Enter password:
$ ls -lrt ~/backup/db/
total 776
-rw-r--r--  1 ama  staff  199220 Mar 10 06:45 keycloak_db_prod_2017-03-10_06:44.sql
-rw-r--r--  1 ama  staff  191281 May  8 06:21 keycloak_db_local_2017-05-08_06:21.sql
```

## Setup the new server
Download the newer version of keycloak

```
$ cd /opt
$ wget https://downloads.jboss.org/keycloak/3.1.0.Final/keycloak-3.1.0.Final.zip
$ unzip keycloak-3.1.0.Final.zip
$ ls -lrt
total 2308416
drwxr-xr-x@ 17 ama   staff        578 Feb 25  2016 keycloak-1.7.0.Final
-rw-r--r--@  1 ama   staff  150604116 Mar  3  2016 keycloak-1.9.0.Final.tar.gz
drwxr-xr-x  14 ama   staff        476 Mar 14 11:00 keycloak-2.5.5.Final
-rw-r--r--   1 ama   staff  175024577 Mar 14 13:13 keycloak-2.5.5.Final.zip
drwxr-xr-x@ 19 ama   staff        646 Apr  8 11:44 keycloak-1.9.0.Final
lrwxr-xr-x   1 ama   staff         20 Apr  8 11:45 keycloak -> keycloak-2.5.5.Final
drwxr-xr-x  15 ama   staff        510 May  3 06:10 keycloak-3.1.0.Final
-rw-r--r--   1 ama   staff  173667072 May  3 08:53 keycloak-3.1.0.Final.zip
```

### Adjust the symbolic link

```
$ rm /opt/keycloak
$ cd /opt
$ ln -s keycloak-3.1.0.Final keycloak
```

### Configure MySql on new server

Please see [Move keycloak database from H2 to MySql](https://github.com/Codingpedia/bookmarks/wiki/Move-keycloak-database-from-H2-to-MySql)

### Do a diff on the old and new `standalone.xml` files

```
$ diff /opt/keycloak/standalone/configuration/standalone.xml /opt/keycloak-2.5.5.Final/standalone/configuration/standalone.xml
394a406
>                 <default-provider>jpa</default-provider>
400a413,421
>             <spi name="realm">
>                 <default-provider>jpa</default-provider>
>             </spi>
>             <spi name="user">
>                 <default-provider>jpa</default-provider>
>             </spi>
>             <spi name="userFederatedStorage">
>                 <default-provider>jpa</default-provider>
>             </spi>
406a428,430
>             <spi name="authorizationPersister">
>                 <default-provider>jpa</default-provider>
>             </spi>
455c479
<     <socket-binding-group name="standard-sockets" default-interface="public" port-offset="${jboss.socket.binding.port-offset:0}">
---
>     <socket-binding-group name="standard-sockets" default-interface="public" port-offset="${jboss.socket.binding.port-offset:300}">
```

Initially just adjust the offset to **300**, as previously and then start the server.
Looks all right. Can login in the admin console, all clients properly configured etc.

### Copy codingpedia login theme

Copy the [codingpedia folder](https://github.com/Codingpedia/bookmarks-keycloak-themes/tree/master/src/main/resources/theme/codingpedia) to `KEYCLOAK_HOME/themes``

## Update Keycloak adapters
   
Adjust the keycloak depedency version in package.json in the front-end and back-end projects.
Do a `npm install` and test if everything is working as before...



