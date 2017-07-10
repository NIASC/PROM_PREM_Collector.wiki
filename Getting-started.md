# Table of Contents
+ [[Introduction|Getting started#introduction]]
+ [[Prerequisites|Getting started#prerequisites]]
+ [[Getting started|Getting started#getting-started]]
    + [[Downloading the files|Getting started#downloading-the-files]]
        + [[Using XAMPP|Getting started#using-xampp]]
    + [[Configuration|Getting started#configuration]]
        + [[Using MySQL|Getting started#using-mysql]]
        + [[Not using MySQL|Getting started#not-using-mysql]]
        + [[Using email-based registration|Getting started#using-email-based-registration]]
    + [[Build and run|Getting started#build-and-run]]
+ [[Troubleshooting|Getting started#troubleshooting]]

# Introduction
In order to build and run this project there are some prerequisites. The prerequisites are labeled based on their importance in this project. These labels are:
+ __[Core]__: Minimum requirements; required to run/build the software.
+ __[Impl]__: Required for the default implementation.
+ __[incl]__: Dependency is included in the software.

# Prerequisites
+ __[Core]__ [Java Development Kit](http://openjdk.java.net/) version 8 or later. For the JVM and compiler.
+ __[Core]__ [Apache Ant](https://ant.apache.org/). For building the project. Alternatively you can import the project to your IDE which may provide you with a way to build the project.
+ __[Impl]__ [XAMPP](https://www.apachefriends.org/index.html) version 7.1.4 (or similar). For Starting MySQL.
+ __[Impl, incl]__ [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) (version 5.1.42 included). For MySQL interface to Java.
+ __[Impl, incl]__ [GNU JavaMail](https://www.gnu.org/software/classpathx/javamail/javamail.html) (version 1.1.2 included). For email to work.
+ __[Impl, incl]__ [GNU JAF](https://www.gnu.org/software/classpathx/jaf/jaf.html) (version 1.1.1 included). For email to work.
+ __[Impl, incl]__ [GNU inetlib](https://www.gnu.org/software/classpathx/inetlib/inetlib.html) (version 1.1.1 included). For email to work.

# Getting Started
This section will guide you through the process of getting the program up and running; from downloading the source to building an running it.
## Downloading the files
You can download the project using `git` or download it as a zip.
### Using XAMPP
Download the project to you _htdocs_ directory (On a GNU+Linux machine with XAMPP this should be located in _/opt/lampp/_).

## Configuration
These configuration steps are needed for the current implementation. You are free to replace this implementation with your own as long as you implement the interfaces located in _src/implement/_.
### Using MySQL
+ Start MySQL (by starting XAMPP) and create a new database.
+ Import the data from _sql/prom_prem_db.sql_ to your new database.
+ Open _src/implement/settings.ini_
    + Change `url` to the url of your database.
    + Change `db_login` to your database login name.
    + Change `db_password` to your database password.

### Not using MySQL
The information messages and error messages (defined in `Messages` located in package `core.interface`) are defined by their names in the current database. If you want to use a different database you have to name your messages the same.

### Using email-based registration
+ Open _src/implement/mail_settings.txt
    + Change `mail.host` to the address of your mail server.
    + Change `mail.smtp.port` to the port of your mail server.
    + Change `mail.transport.protocol` the the protocol you use to communicate with your mail server.
+ Open _src/implement/mailaccount_settings.ini
    + Change `admin_email` to the email address that will administer registration requests.
    + Change `server_email` to the email address that your server will use to send registration registration request from.
    + Change `server_password` to the password of the server's email account.

## Build and run
Before you start the program you need to make
Navigate to the project folder (it should contain a file called _build.xml_). The build file supports the following operations:
+ `ant build` Compiles the source from _src/_ and places it in _build/_ and links the external libraries located in _libs/_.
+ `ant clean` Deletes the _build/_ directory and its subdirectories; "cleans up the build process."
+ `ant jarmain` Builds the project and puts it in a _java archive_ (jar file). This file will run from the _Main_ class.
+ `ant jarmanage` Builds the project and puts it in a _java archive_ (jar file). This file will run from the _Manage_ class.
+ `ant Manage` Starts the part of the program that allows you to add clinics and users to the database. For administration purpose only.
+ `ant Main` Starts the questionnaire application (Main program).

# Troubleshooting
This section will attempt to address any issues encountered during the setup.<br>
Below you will find solutions to problems encountered when setting up this program on a fresh Ubuntu 16.04 install.

+ [[Database error on startup|Getting started#database-error-on-startup]]
+ [[JVM Crashes on startup|Getting started#jvm-crashes-on-startup]]

### Database error on startup
This means that the program was unable to connect to the database (or that the database is empty). Please ensure that
+ your database is up and running (if you use the default implementation and XAMPP this can be done by navigating to the XAMPP root folder and run `./xampp start` to start MySQL).
+ you have created a database and imported the database template `prom_prem_db.sql` (located in `sql/`) to your database.
+ if you are using the default implementation (i.e. using a MySQL database) you have entered the correct settings in `settings.ini` (located in `src/implementation/`).

If you are using a fresh install of XAMPP chances are that your root account does not require password to login. This (in addition to being very insecure) can cause trouble when connecting to the database since this program is set to provide login details. Here is how you can solve this:
+ Navigate to your XAMPP root directory (on a GNU+Linux machine this should be located in `/opt/lampp/`).
+ Open `config.inc.php` located in `<XAMPP root>/phpmyadmin/` and find these lines:
```php
/* Authentication type */
$cfg['Servers'][$i]['auth_type'] = 'config';
$cfg['Servers'][$i]['user'] = 'root';
$cfg['Servers'][$i]['password'] = '';
```
+ Change the `auth_type` field to 'cookie'. It should look like this
```php
/* Authentication type */
$cfg['Servers'][$i]['auth_type'] = 'cookie';
$cfg['Servers'][$i]['user'] = 'root';
$cfg['Servers'][$i]['password'] = '';
```
This should get your database compatible with the program and is enough to run a local MySQL server. These setting, however, are not secure enough for hosting the database on a remote server but this topic is outside the scope of this wiki.

### JVM Crashes on startup
It appears that there is an issue with JDK 9 and loading fonts. Until this has been resolved you should use JDK 8.