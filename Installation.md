 Websocket chat can be incorporated to an existing grails app running ver 2.3>+. Supports both resource (pre 2.4) /assets (2.4+) based grails sites.


###### Plugin will work with tomcat 7.0.54 + (inc. 8) running java 1.7+
If you are using Grails 2.3X please check your BuildConfig.groovy and ensure you have tomcat set to 7.0.55, refer to https://github.com/vahidhedayati/grails-wschat-plugin/issues/5:

```groovy
   build ":tomcat:7.0.55"
```

This plugin will not work on grails app older than 2.3. Since tomcat:7.054/7.055 requires grails applications 2.3+


###### Dependency (Grails 2.3+) :
```groovy
	compile ":wschat:1.25"
```

[codebase for grails 2.X](https://github.com/vahidhedayati/grails-wschat-plugin/tree/grails2)

###### Dependency (Grails 3.X) :
```groovy
	compile "org.grails.plugins:wschat:3.0.4"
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
