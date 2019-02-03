Welcome to the pogorobot wiki!

If you have a compiled jar you can just start.
To compile yourself use mvn in the root direcory of this project:

`mvn clean install`

All you need is java (>=8), a database (tested with mysql, postgres should also be possible, ask for help) and a directory-structure with files like this (attention: you have to edit the config-files):

 `|- telegrambot-x.y.z.jar`<br>
 `|- config - botconfig.properties`<br>
 `|- config - groupraidmonsters.txt`<br>
 `|- config - geofences.txt`<br>
 `|- config - groupchatid.txt`<br>
 `|- config - groupgeofences.txt`<br>
 `|- config - groupiv.txt`<br>
 `|- config - groupmonsters.txt`<br>
 
Then you should be able to start from this directory with something like

`java -Dext.properties.dir=file:$PWD/config -XX:CompressedClassSpaceSize=190m -XX:MetaspaceSize=256M -Xmx600m -jar telegrambot-x.y.z-exec.jar`
