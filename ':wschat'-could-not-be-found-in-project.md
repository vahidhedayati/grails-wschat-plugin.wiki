
```
$ grails run-app

FAILURE: Build failed with an exception.

* Where:
Build file '/home/user/grails/testwschat3/build.gradle' line: 74

* What went wrong:
A problem occurred evaluating project ':testwschat3'.
> Project with path ':wschat' could not be found in project ':testwschat3'.

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output.

BUILD FAILED

Total time: 3.827 secs
| Error Error initializing classpath: Project with path ':wschat' could not be found in project ':testwschat3'. (Use --stacktrace to see the full trace)

```


Solution:
It appears we are referring and requiring wshcat plugin but folder is called  grails-wschat-plugin, so when it tries to include wschat. It can't find it !!



```
cat ../settings.gradle 
include 'testwschat3','wschat'


$ cd ..
$ mv grails-wschat-plugin wschat
```


Now works 
```
 grails run-app
```
