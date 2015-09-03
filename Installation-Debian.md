The Server is written in Ada. A lot of the application logic is done inside of stored procedures, which are written for PostgreSQL.
As the server only runs on HTTPS, there is a requirement for OpenSSQL. So, let's go through the steps.

# Prerequisits

## Always required

### [Ada Web Server](http://libre.adacore.com/tools/aws/) in version 3.2.0

Hell, this is some great piece of software!
* package: libaws3.2.0
* for compiling from source: libaws3.2.0-dev

### GNATColl library.

* package: libgnatcoll1.6
* for compiling from source: libgnatcoll1.6-dev

### [PostgreSQL](http://www.postgresql.org)

PostgreSQL is a great database software. I actually have no clue which version is the minimum required, but I use 9.4. Prepare a database user to run with, and set up all required configurations. And you need the pgcrypto extension.  
* So, install the following packages: postgresql, postgresql-client, postgresql-contrib-9.4, libpq5 (Change the version numbers accordingly.)
* for compiling from source: libpq-dev
* Create a database user  
  The default database name is "rpg". If you want another one, change every occurrence of "rpg" in every sql/\*.sql file, and also adapt the config.ini.
* Create the according [.pgpass](http://www.postgresql.org/docs/9.4/static/libpq-pgpass.html) file in the home directory.
* Create a .pgpass file in the home directory of the user, who runs the server. You find the information about this in the web.

### OpenSSL

For encryption, OpenSSL is required.
* Install libssl1.0 (change the version number accordingly)
* Create a keypair, and adopt the names in the config.ini file. (Standard: aws-server.key and aws-server.cert)
If you want to compile from source, maybe you also need libssql-dev.

### Image resizing tool.

There is a gallery feature included, and therefore, the images have to be resized to a thumbnail with a maximum dimension of 200x200 pixels, and a medium version with 600x600 pixels. Maybe, this will change in the future, though, as pixels shrink further.
* install imagemagick
You can also choose another tool. But then adapt the convertingscript with you program.

### [Dojo Toolkit](http://dojotoolkit.org)

* The Dojo Toolkit, v1.10. Simply put the dojo directory into static/js/.

### Database dumps

Dump the database sometimes! In terms of testing, I have been best example for how _not_ to do it right. Testing was most times destructive, simple trying if it works. So, there is the small script rpgbkp, which you could put into a cronjob to run sometimes. (Also, I am no god, so I won't say something like "it should be save" - simply, do backups and tell me if something is weird).

## Maybe required

### make

You do not really need the "make" tool, but you can use it. package: make

### GNU screen

You should run the server somewhere in the background. But I somehow don't get it up and running with systemd. So, either try it yourself, or simply start it in a screen session and detach it.

## Last reminders

* For another database name than "rpg": change the name also in the sql/\*.sql files.
* For compiling from source: 
  * How much debugging information do you want to print? Probably, nothing at all. Change the Log_Level in util.ads to None. This also blocks exeptions from being printed.

## Installation

### Install

This is not really an installation ... it is more like a start.

* For compiling from source: Run "make", or run the command in the "all:" section of makefile.
* For _not_ compiling from source: Place the binary from the releases into the repository's root directory.
* Run the sql/database.sql script to create all tables and so on.
  * Go into the sql directory
  * Log into psql (psql -U <username>)
  * type: \ir database.sql
* Start screen or try get it up and running with systemd.
* Start the server with ./server (or server.<ext> if you haven't renamed it)

You now should be able to connect to it via your browser (https://<ip-address>:<Port>). Can you see it? I hope so! Please give me feedback, if you had struggles.

## Plans for the future

* Minify the JavaScript sources. They are far too big.
* Clean the JavaScript files. The naming scheme should be made consistent, and also the structure inside the packages.
* It would be cool to have a site with an overview over all permissions.
* Understand, how to extend marked correctly, to add more features to the textlayout (easier private regions, and maybe some other stuff.)
* Test everything ... :D
* React to your ideas!
* Error / notification messages are not good yet.
  * They should be printed better to the user
  * Or printed at all, if necessary.
* i18n would be nice ...