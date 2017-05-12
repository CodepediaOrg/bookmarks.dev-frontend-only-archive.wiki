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

## Create the codingpedia realm and a test user

### Create the codingpedia realm

To create a new realm, complete the following steps:

1. Log in to the {{book.project.name}} Admin Console using the **admin** account you previously.

Admin Console Link::
  [http://localhost:8080/auth/admin/](http://localhost:8080/auth/admin/)

2. In the top left corner dropdown menu that is titled `Master`, click *Add Realm*.  If you are logged in to the master realm this dropdown menu lists all the realms created. The Add Realm page opens. 

Add Realm Menu


You will be creating a brand new realm from scratch so
type `codingpedia` for the realm name and click `Create`.

Create Realm
![Create realm](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/create-realm.png)

After creating the realm the main Admin Console page opens. The current realm is now set to `codingpedia`. You can switch between managing the `master` realm and the realm you just created by clicking the top left corner dropdown menu.

### Create the test user

To create a new user in the `codingpedia` realm as well as a temporary password for that account, complete the following steps:

1. In the left menu bar click *Users*. The user list page opens.

![Users](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/users.png)

2. On the right side of the empty user list, click *Add User*.

Add User
![Add User](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/add-user.png)

3. The only required field is `Username`.  When you are finished, click *Save*.  The management page for your new user opens.

4. The next step is to define a temporary password for your new user. Click the *Credentials* tab.
+

Set Temporary Password
![Credentials](https://github.com/Codingpedia/bookmarks-api/blob/develop/resources/wiki/images/keycloak-setup/credentials.png)

5. Type a new password and confirm it. A red *Reset Password* button is displayed.
6. Click *Reset Password* to reset the user password to the new one you specified.  

> This password is temporary and the user will be required to change it after first login. You can make it permanent by flipping the *Temporary* switch from *On* to *Off* before clicking *Reset Password*.

## Create bookmarks clients in the codingpedia realm

We need to secure our front-end application ([bookmarks](https://github.com/Codingpedia/bookmarks)) and our REST back-end api([bookmarks-api](https://github.com/Codingpedia/bookmarks-api)).

References:
[Securing Microservices with Keycloak](http://www.codingpedia.org/keycloak/securing-microservices-with-keycloak/)