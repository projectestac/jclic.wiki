## JClic Reports Server with Tomcat and MySQL in Ubuntu

[Apache Tomcat](http://jakarta.apache.org/tomcat) is a free Java application server that allows to deploy
and operate applications based on Servlets and JSP.

[MySQL](http://www.mysql.com) is a professional database system database, available under open source
licenses for different types of computers and operating systems.

The advanced JClic reports server is more versatile and powerful than the standard one, but requires
some basic knowledge about administration of Linux systems. The standard mode, based on Java WebStart,
can be launched from a graphic environment and it's easy to configure and mantain.

This guide has been tested with Ubuntu 14.04 (updated Nov. 2015), using Tomcat 7.0 and MySQL 5.5

To install and configure JClic Reports in advanced mode just open a console in your Ubuntu and enter
the following commands:

### 1. Installing MySQL and Tomcat

        sudo apt-get install install mysql-server mysql-client libmysql-java tomcat7

A password for the MySQL `root` user will be prompted during installation. Please remember what you enter!

### 2. Creating a MySQL database for JClic

We will start downloading a set of test data that can be safely deleted at the end of the setup process.

    wget http://clic.xtec.cat/pub/reports/jclic_test_mysql.zip
    unzip jclic_test_mysql.zip

This will generate the file `jclic_test_mysql.sql`

The next step will be to create a database and a MySQL user authorized to operate with it. The name and
password used in this example (currently `jclic_user` and `jclic_pwd`) can be changed with whatever you
prefer.

    mysql -u root -p

At this point, you will be prompted for the password of the MySQL `root` user. The following commands are
for the MySQL console:

    CREATE DATABASE JClicReports;
    GRANT ALL PRIVILEGES ON JClicReports.* TO jclic_user IDENTIFIED BY 'jclic_pwd' WITH GRANT OPTION;
    exit

Now, launch again the MySQL console but as this newly created user:

    mysql -u jclic_user -p

At this point, you will be asked for the password of `jclic_user` (in this example, `jclic_pwd`)

    USE JClicReports;
    \. jclic_test_mysql.sql

This will import the sample data. Please mind the `\.` and the whitespace before the file name.

To check if all was fine, launch this command:

    SELECT * FROM JCLIC_USERS;

A list of sample users will be shown. Then, exit MySQL:

    exit





   

