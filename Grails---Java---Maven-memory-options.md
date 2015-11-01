
Memory Configuration (SHOULD NOT be required under Grails 3 under development)
This should not be required but if you run into Heapspace issues you could try these:
```bash
export GRAILS_OPTS="-Xmx1G -Xms1024m -XX:MaxPermSize=1024m"
export MAVEN_OPTS="-XX:MaxPermSize=1024m -Xms1024m -Xmx1024m"
export JAVA_OPTS='-server -Xms1024m -Xmx1024m -XX:PermSize=1024m -XX:MaxPermSize=1024m'
```

before running grails run-app
