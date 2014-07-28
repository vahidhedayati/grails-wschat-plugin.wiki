```
class ChatterController {
def userService

    def index() { 
		if (session.user) {
			def chatTitle=grailsApplication?.config?.wschat.title ?: 'Grails Websocket Chat'
			def chatHeader=grailsApplication?.config?.wschat.heading ?: 'Grails websocket chat'
			def hostname=grailsApplication?.config?.wschat.hostname ?: 'localhost:8080'
			def chatuser=userService.returnRealUser(session.user)
			render (plugin: 'wschat', view : '/wsChat/chat', model: [chatuser:chatuser, chatTitle:chatTitle,chatHeader:chatHeader, now:new Date(),hostname:hostname])
		}else{
			render "You must be logged in to use this feature"
		}
	}
}
```

In this controller I have defined the actual values I wish to pass to the plugin, and defined chatuser to go off and look up logged in user, then return their real name for the chat room

