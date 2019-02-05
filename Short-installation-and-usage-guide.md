## Prerequesits:

* Database (atm only mySQL, i'm working on Postgres)
* Java 8 or higher
* at least 400 MB RAM available - e.g. Raspi running here for small community here ;) 

## Getting your executable jar

There are 2 ways:

* If you have a compiled jar you can just begin. (Precompiled by Travis CI -> [pogorobot-1.0.5-exec.jar](https://dl.bintray.com/theyellow/repo/io/github/theyellow/pogorobot/1.0.5/pogorobot-1.0.5-exec.jar) )

* Compile yourself, use mvn in the root direcory of this project: 

`mvn clean install`

in ./target/ you'll find the compiled jar, the right one should end with _-exec.jar_ . Copy it to the folder where you want to run your bot.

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

The other files are for configuring the bot for all your groups and channels. Also define the areas there that your users should be able to choose in your bot.

When you're done with configuration you can run your bot with java.

## Run your bot

Now you are able to start from this directory with something similar like 

`java -Dext.properties.dir=file:$PWD/config -XX:CompressedClassSpaceSize=190m -XX:MetaspaceSize=256M -Xmx600m -jar telegrambot-x.y.z-exec.jar`
<br>
(This is a low-memory-profile for Raspi, change memory-settings if you have more)