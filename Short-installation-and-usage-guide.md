## Prerequesits:

* Database (MySQL/MariaDB or PostgreSQL)
* Java 8 or higher
* at least 400 MB RAM available - e.g. Raspi running here for small community here ;) 

## Preparation:

For MySQL/MariaDB only:
Set storage engine to innoDB because transaction are used. Non-transactional engines like MyISAM are not tested...
The easiest way is editing mysql config file (my.cnf or my.ini depending on your operation system) and set the default storageEngine:
Your just have to add the line 
`default-storage-engine = InnoDB `
under the `[mysqld]` section

Now you build your own, empty database:

`CREATE DATABASE telegramdb;`

## Getting your executable jar

There are 2 ways:

* If you have a compiled jar you can just begin. (Precompiled by Travis CI -> [pogorobot-1.1.0-exec.jar](https://dl.bintray.com/theyellow/repo/io/github/theyellow/pogorobot/1.1.0/pogorobot-1.1.0-exec.jar) )

* Compile yourself, use mvn in the root direcory of this project and use according to your database: <br>
***
`mvn clean install -P mysql`<br>
or<br>
`mvn clean install -P postgres`<br>

In ./target/ you'll find the compiled jar, the right one should end with _-exec.jar_ . Copy it to the folder where you want to run your bot.<br>
***

## Configuration

In your runtime-folder you should have a directory-structure with files like below (name of directory doesn't
matter), you can download directly from GitHub [example-files](https://github.com/theyellow/pogorobot/tree/master/config-example)

 `~/telegrambot/telegrambot-x.y.z-exec.jar`<br>
 `~/telegrambot/config/botconfig.properties`<br>
 `~/telegrambot/config/groupraidmonsters.txt`<br>
 `~/telegrambot/config/geofences.txt`<br>
 `~/telegrambot/config/groupchatid.txt`<br>
 `~/telegrambot/config/groupgeofences.txt`<br>
 `~/telegrambot/config/groupiv.txt`<br>
 `~/telegrambot/config/groupmonsters.txt`<br>
 
The main configuration file is config/botconfig.properties, there you should adjust main settings like bot-token and database connection.

The other files are for configuring all your groups and channels. You can also define the areas there that your users should be able to choose in your bot. This configuration is a little bit complex, another Wiki-page coming soon will help you creating your own set of config-files.

When you're done with configuration you can run your bot with java.

## Run your bot

Now you are able to start from this directory with something similar like 

`java -Dext.properties.dir=file:$PWD/config -jar telegrambot-x.y.z-exec.jar`