## Grails Websocket chat can be added toan existing grails app running ver 2.3>+. 

##### Supports both resource (pre 2.4) /assets (2.4+) based grails sites.


###### Dependency (Grails 2.3+) :
```groovy
	compile ":wschat:1.31"
```

[codebase for grails 2.X](https://github.com/vahidhedayati/grails-wschat-plugin/tree/grails2)

###### Dependency (Grails 3.0) :
```groovy
	compile "org.grails.plugins:wschat:3.0.11"
```

###### Dependency (Grails 3.1.4+) :
```groovy
	compile "org.grails.plugins:wschat:3.0.16"
```
This plugin will not work on Grails 3.1.0~3.1.4. [Read more about issue here](https://github.com/vahidhedayati/grails-wschat-plugin/issues/21#issuecomment-268645175)


[codebase for grails 3.X](https://github.com/vahidhedayati/grails-wschat-plugin/)



##### Access URL: 

This plugin provides  basic chat page, once installed you can access Grails 2:

```
http://localhost:8080/yourapp/wsChat/
```

Grails 3:
```
http://localhost:8080/wsChat/
````



#### Grails 2 Tomcat Listeners :

###### Plugin will work with tomcat 7.0.54 + (inc. 8) running java 1.7+

If you are using Grails 2.3X please check your BuildConfig.groovy and ensure you have tomcat set to 7.0.55, refer to https://github.com/vahidhedayati/grails-wschat-plugin/issues/5:

```groovy
   build ":tomcat:7.0.55"
```

This plugin will not work on grails app older than 2.3. Since tomcat:7.054/7.055 requires grails applications 2.3+

I attempted to go lower and added websocket as a dependency, the next issue hit was Transactions which the new grails libraries appears to not be compatible with apps older than 2.3



#### Grails 3 Spring Boot / Running in tomcat Production:

With grails 3 and introduction of spring boot, there is no longer a tomcat defined in your build.gradle instead the chat websocket listeners are activated through spring boot. This also means if you are planning to run in production that you should think about producing a jar file and doing java -jar your_app.jar instead of looking to produce a .war file to drop into tomcat.

[grails-3-0-9-websocket-404-error](http://stackoverflow.com/questions/33914793/grails-3-0-9-websocket-404-error?noredirect=1#comment55599006_33914793)
Thanks to [Akiong](https://github.com/akiong) and gryphonest :+1: 

> get this answer from grails.slack.com gryphonest: this might not be your problem, but we had some issues deploying a websocket-enabled app (Grails 3.0.9, Tomcat 7) simply because the websocket connection was configured to connect at the root context. Which worked under grails run-app, because the app was running as localhost:[port]/, but failed on Tomcat because the app was deployed as server:[port]/[​*appname*​]/(edited) ​[9:11] We just changed our tomcat config to deploy the WAR file to the root context and it works fine now

This is what needs to be done to get it to work in tomcat production for a grails 3 app.