## Grails Websocket chat can be added toan existing grails app running ver 2.3>+. 

##### Supports both resource (pre 2.4) /assets (2.4+) based grails sites.


###### Dependency (Grails 2.3+) :
```groovy
	compile ":wschat:1.28-SNAPSHOT1"
```

[codebase for grails 2.X](https://github.com/vahidhedayati/grails-wschat-plugin/tree/grails2)

###### Dependency (Grails 3.X) :
```groovy
	compile "org.grails.plugins:wschat:3.0.7"
```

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



#### Grails 3 Spring Boot:
With grails 3 and introduction of spring boot, there is no longer a tomcat defined in your build.gradle instead the chat websocket listeners are activated through spring boot. This also means if you are planning to run in production that you should think about producing a jar file and doing java -jar your_app.jar instead of looking to produce a .war file to drop into tomcat.

This relates to this specific plugin/project since it is adding extra stuff to spring boot start up process which will not be activated if final product is a war file being run in tomcat.

