## JClic Reports Server with Tomcat and MySQL on Linux, Windows and MacOS

## UPDATED 18 January 2019

We have now a [Docker](https://www.docker.com/) image for JClic Reports, so manual deploying is no longer needed!

The operations described on this page are now also valid for Windows, Mac OS and all Linux systems (Ununtu, Linkat, Debian, Fedora, CentOS...)

---

[Apache Tomcat](http://jakarta.apache.org/tomcat) is a free Java application server for applications based on Servlets and JSP.

[MySQL](http://www.mysql.com) and [MariaDB](https://mariadb.org/) are professional database systems, available under open source licenses for different types of computers and operating systems.

The advanced JClic reports server is more versatile and powerful than the standard one, but requires some basic knowledge about administration of Linux systems. The standard mode, based on Java WebStart, can be launched from a graphic environment and it's easy to configure and mantain.


### 1. Installing the JClic Reports server

Install Docker and launch the provided container following the directions in: [dist/docker/reports/README.md](https://github.com/projectestac/jclic/tree/master/dist/docker/reports)

After doing this, launch the JClic reports system navigating to this URL with your favorite browser:

    http://localhost:8080/reports

If all was OK, a menu will be shown. Enter on _User reports_ and click twice on _Send data..._
You must see a page similar to this one:

[[/images/JClicUserReports.png]]

You can also take a look to _Group reports_ and _Activity reports_.

To clear the sample data and leave the database ready for new groups and users, just go to _Group admin_, enter on the _Test_ group and click on _delete reports_. This will clear all user data associated to this group. Finally, click on _delete_ to drop the `Test` group. The database is then empty and ready for new groups and users.

You can also navigate to the _Administration_ page and perform two important operations:

- Set a password, so only authorized people will be able to access the application.
- To decide a user's policy. You have three options:
  - To allow any user to create groups and register with any login name.
  - To manually create the groups and let the students to register on them when accessing JClic for first time.
  - To manually create all groups and users, or import it from another database. To import users, please consult the [table schema](http://clic.xtec.cat/pub/reports/JClicReports_tables_es.pdf) of JClic Reports.

In most cases the second option is the best. Later, you can block the creation of new users when all students have been registered.

### 2. Configuration of JClic clients

The reports server is now alive, but in order to start collecting data you must instruct all JClic clients about where to send the results of the activities done by the students:

* First of all, you must know the **IP address** (or name) of the reports server, and the port used by Tomcat (usually `8080`)
* Start [JClic Player](http://clic.xtec.cat/jnlp/jclic/player.jnlp) from any computer connected to the local network. This can be done using the button located in the [download page](http://clic.xtec.cat/en/jclic/download.htm) of JClic, or from the shortcuts created in the desktop and the start menu when JClic is installed locally.
* In JClic Player, go to _Tools_ >> _Settings..._ >> _Reports_ and check _Write scores to a database_. Then select _Connect to JClic report server_ and write in _Host_:
    `xxxx:8080/reports`
... where `xxxx` is the name or IP of the server, and `8080` is the port number used by Tomcat. Don't write "http://" nor any other prefix before the server's name or IP.
* Confirm the changes and restart JClic Player. If all is OK, you will have to select a group, then a user from this group and, optionally, enter the user's password. When logged in, JClic player will start reporting the results of all the activities played during the session.
* Repeat these steps in all computers where the JClic Reports System will be used.

The URL used to read and manage reports from any computer will be: `http://xxxx:8080/reports` (where `xxxx` is the name or IP address of the server)
