## JClic Reports Server with Tomcat and MySQL in Ubuntu

[Apache Tomcat](http://jakarta.apache.org/tomcat) is a free Java application server for applications based on Servlets and JSP.

[MySQL](http://www.mysql.com) is a professional database system database, available under open source licenses for different types of computers and operating systems.

The advanced JClic reports server is more versatile and powerful than the standard one, but requires some basic knowledge about administration of Linux systems. The standard mode, based on Java WebStart, can be launched from a graphic environment and it's easy to configure and mantain.

This guide has been tested with Ubuntu 14.04 (updated Nov. 2015), using Tomcat 7.0 and MySQL 5.5

To install and configure JClic Reports in advanced mode just open a console in your Ubuntu and enter the following commands:

### 1. Installing MySQL and Tomcat

To download and install the required packages, justopen a terminal and run:

    sudo apt-get install mysql-server mysql-client libmysql-java tomcat7

A password for the MySQL `root` user will be prompted during installation. Please remember what you enter!

### 2. Creating a MySQL database for JClic

We will download also a set of test data. This data will be deleted at the end of the setup process.

    wget http://clic.xtec.cat/pub/reports/jclic_test_mysql.zip
    unzip jclic_test_mysql.zip

This will generate a file named `jclic_test_mysql.sql`

The next step will be to create a database and a MySQL user authorized to operate with it. You can change the name and password used in this example (`jclic_user` and `jclic_pwd`) with whatever you prefer.

    mysql -u root -p

At this point, you will be prompted for the password of the MySQL `root` user.

The following commands will be written on the MySQL console:

    CREATE DATABASE JClicReports;
    GRANT ALL PRIVILEGES ON JClicReports.*
    TO jclic_user IDENTIFIED BY 'jclic_pwd'
    WITH GRANT OPTION;
    exit

Now, launch again the MySQL console and log-in as the newly created `jclic_user`:

    mysql -u jclic_user -p

You will be asked for the password of `jclic_user` (`jclic_pwd`)

At this point, we will switch to the `JClicReports` database and proceed to import the sample data.

    USE JClicReports;
    source jclic_test_mysql.sql

To check if all was fine, launch this command:

    SELECT * FROM JCLIC_USERS;

A list of sample users will be shown. Then, exit MySQL:

    exit

### 3. Configuring MySQL to work with Tomcat

In order to operate with MySQL, a symlink must be created in Tomcat's `lib` folder.

    cd /usr/share/tomcat7/lib
    sudo ln -s /usr/share/java/mysql-connector-java.jar .

(don't forget the whitespace and the dot at the end of this command!)

### 4. Deploying JClicReports in Tomcat

Deploying apps in Tomcat is very easy: just download and drop the `war` file in the `webapps` folder:

    cd /var/lib/tomcat7/webapps
    sudo wget http://clic.xtec.cat/pub/reports/reports.war

You must also create a configuration file. Let's download a pre-build template:

    cd /usr/share/tomcat7
    sudo wget http://clic.xtec.cat/pub/reports/jclicReports.properties

You can edit `jclicReports.properties` (as root) with your preferred text editor to match your specific settings (MySQL user and password, database name, folder for log files, etc). The original file contains the default values, so if you have used the settings proposed in this document, no changes are needed.

### 5. Final checking and cleaning

To launch the JClic reports system with the demo data, just open this URL in your favorite browser:

    http://localhost:8080/reports

If all was OK, a menu will be shown. Enter on _User reports_ and click twice on _Send data..._
You must see a page similar to this one:

![JClic Reports - User report](images/JClicUserReports.png)

You can also take a look to _Group reports_ and _Activity reports_.

To clear the sample data and leave the database ready for new groups and users, just go to _Group admin_, enter on the _Test_ group and click on _delete reports_. This will clear all user data associated to this group. Finally, click on _delete_ to drop the `Test` group. The database is then empty and ready for new groups and users.

You can also navigate to the _Administration_ page and perform two important operations:

* Set a password, so only authorized people will be able to access the application.
* To decide a user's policy. You have three options:
 - To allow any user to create groups and register with any login name.
 - To manually create the groups and let the students to register on them when accessing JClic for first time.
 - To manually create all groups and users, or import it from another database. To import users, please consult the [table schema](http://clic.xtec.cat/pub/reports/JClicReports_tables_es.pdf) of JClic Reports.

In most cases the second option is the best. Later, you can block the creation of new users when all students have been registered.

### 6. Configuration of JClic clients

The reports server is now alive, but in order to start collecting data you must instruct all JClic clients about where to send the results of the activities done by the students:

* Firs of all, you must know the **IP address** (or name) of the reports server, and the port used by Tomcat (usually `8080`)
* Start [JClic Player](http://clic.xtec.cat/jnlp/jclic/player.jnlp) from any computer connected to the local network. This can be done using the button located in the [download page](http://clic.xtec.cat/en/jclic/download.htm) of JClic, or from the shortcuts created in the desktop and the start menu when JClic is installed locally.
* In JClic Player, go to _Tools_ >> _Settings..._ >> _Reports_ and check _Write scores to a database_. Then select _Connect to JClic report server_ and write in _Host_:
    `xxxx:8080/reports`
... where `xxxx` is the name or IP of the server, and `8080` is the port number used by Tomcat. Don't write "http://" nor any other prefix before the server's name or IP.
* Confirm the changes and restart JClic Player. If all is OK, you will have to select a group, then a user from this group and, optionally, enter the user's password. When logged in, JClic player will start reporting the results of all the activities played during the session.
* Repeat these steps in all computers where the JClic Reports System will be used.

The URL used to read and manage reports from any computer will be: `http://xxxx:8080/reports` (where `xxxx` is the name or IP address of the server)



