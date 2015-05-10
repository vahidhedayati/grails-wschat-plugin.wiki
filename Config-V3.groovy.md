For a very basic test across two pc's on my lan I was running this configuration: Please note configuration now kept in application.groovy:

```
testwschatg3$ cat grails-app/conf/application.groovy 
wschat.add.appName='no'
wschat.dbsupport='yes'
wschat.defaultperm='admin'
wschat.rooms = ['fred','smith','room3']
wschat.showtitle="no"
wschat.hostname='192.168.1.XXX:8080'
stunServers { iceServers=[ [url: 'stun:stun.l.google.com:19302'] ] }
//wschat.send.leftroom='no'
//wschat.send.joinroom='no'
//config.frontenduser='_frontend'
//config.storeForFrontEnd=false
wschat.dbstore=true
wschat.dbstore_pm_messages=true
wschat.dbstore_room_messages=true
wschat.debug=true
```