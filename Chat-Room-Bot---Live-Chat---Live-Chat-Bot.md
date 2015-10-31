7. [Video 1.23 Add Live chat to your grails application](https://www.youtube.com/watch?v=VrvJNPQ-K7M)

8. [Video 1.23-SNAPSHOT1 Live chat Logs BOT Artificial Intelligence and more](https://www.youtube.com/watch?v=fUIckOntais)

9. [Video 1.24 Chat BOT now working in chat rooms, returning responses and banning/kicking users](https://www.youtube.com/watch?v=jUm7QrQhpTk)


### Chat Bot in main chat rooms:
```groovy
wschat.enable_Chat_Bot=true
wschat.enable_Chat_AI=true
wschat.enable_Chat_BadWords=true
```

By default their set to above values, change them in your config.groovy to disable bad words and Chat AI


### [ChatAI:](https://github.com/vahidhedayati/grails-wschat-plugin/blob/master/grails-app/domain/grails/plugin/wschat/ChatAI.groovy)
```groovy
The process to look up input output would suite something like (if you registered below in your bootstrap):
 * 
 *     ChatAI.findOrSaveWhere(input:'contact number', output: '0800 123456' )
 *     ChatAI.findOrSaveWhere(input:'opening hours', output: '9 - 5' )
```


### [ChatBadWords](https://github.com/vahidhedayati/grails-wschat-plugin/blob/master/grails-app/domain/grails/plugin/wschat/ChatBadWords.groovy)
```groovy
* The process to look up input output would suite something like (if you registered below in your bootstrap):
 * ChatBadWords.findOrSaveWhere(input:'poo', output: '/kickuser' )
 * //minutes months hours years days
 * ChatBadWords.findOrSaveWhere(input:'pants', output: '/banuser', duration: 1  ,period: 'minutes')
 * ChatBadWords.findOrSaveWhere(input:'bastard', output: '/banuser', duration: 1  ,period: 'months')
```

#### 1.24 Live chat:
```gsp
<chat:customerChatButton user="${session.user}"/>
<!-- OR -->
<chat:customerChatButton />

```
If  user is not defined it will default their username to be Guest{sessionID} so their username will default to something like: GuestH5d4F9SDF943JGFHSD9DS  

Config
```groovy
wschat.liveChatAssistant='assistant' // the chat client assistant name.. so if userx requests chat .. userx_assistant = this what this is . 
wschat.liveChatPerm='admin'  // this is the group of users that livechat belongs to and if those uses have an email address in profile they will also be emailed
wschat.liveContactEmail='youremail@gmail.com' // this is the hard coded live chat email 
wschat.liveChatUsername='masterv'  // this is the nickname upon them joining a live request
wschat.liveContactName='Mr V'  // this is the person that email title is set to
wschat.emailFrom="me@domain.com"  //this is for sending emails
wschat.store_live_messages=true  // store records of offline messaging
wschat.enable_AI=true  // enable Aritificial Intelligence ? refer to ChatAI.groovy for example and understanding
wschat.liveChatTitle="My Live chat"
wschat.liveChatAskName='true'
wschat.liveChatAskEmail='true'
```
With this all set - upon someone clicking live chat on the page with that taglib call an email is sent, follow the email link to join that user in the chat room to help them. Watch part 7 of the videos above to understand better.

As described in video 8, the customerChatButton is far from secure, for a more secure method build your own button, like this:

```gsp
<g:if test="${params.chat}">
        we have params
        <chat:customerChat user="myuser" />
</g:if>
<g:else>
        <g:form name="something" action="livechat">
                <g:hiddenField name="chat" value="yes"/>
                <g:submitButton name="Chat" value="chat"/>
        </g:form>
</g:else>
```


#Additional information
-------------


LiveChat - When live bot connects to end user:


At this point you should really ensure the Mail plugin has been configured correctly on your local application. The mail plugin has been installed as part of the wschat plugin 

https://github.com/vahidhedayati/grails-wschat-plugin/blob/master/build.gradle#L70


But needs configuring locally in your application, since the process will attempt to email site admins (users that have logged in to the site and have been given admin privilages when they logged in)


So ensure you have configured Mail correctly :


http://gpc.github.io/grails-mail/guide/2.%20Configuration.html


Do a test from your own controller - ensure you can send a dummy mail to your self, then look at using this chat feature and also then ensure you have added the extra config:

```
wschat.liveChatPerm='admin'  // this is the group of users that livechat belongs to and if those uses have an email address in profile they will also be emailed
wschat.liveContactEmail='me@myemail.com' // this is the hard coded live chat email
wschat.liveChatUsername='Me '  // this is the nickname upon them joining a live request
wschat.liveContactName='Me Me'  // this is the person that email title is set to
```


What is going on well lets look up the message in the code base:


https://github.com/vahidhedayati/grails-wschat-plugin/search?utf8=%E2%9C%93&q=attempting+to+retrieve+a+member+of+staff+for+you

https://github.com/vahidhedayati/grails-wschat-plugin/search?botLiveMessage

https://github.com/vahidhedayati/grails-wschat-plugin/blob/master/grails-app/services/grails/plugin/wschat/auth/WsChatAuthService.groovy



It ends up in :

https://github.com/vahidhedayati/grails-wschat-plugin/blob/master/grails-app/services/grails/plugin/wschat/auth/WsChatAuthService.groovy#L130

```
chatClientListenerService.sendDelayedMessage(currentSession, message,1000)

```

so on line 129 you could do 

```
println "Messaging to admin :  ${message}"

```

You would see what is going on 




You should alternatively be able to see your debug messages if you enable debug /error messages in your logj config:


https://github.com/vahidhedayati/testwschat/blob/035e87d49cb308f421a2b3d04edf1f6357713ea7/grails-app/conf/Config.groovy#L107-L120
```
log4j.main = {
    // Example of changing the log pattern for the default console appender:
    //
    //appenders {
    //    console name:'stdout', layout:pattern(conversionPattern: '%c{2} %m%n')
    //}

	
	error 'grails.plugin.wschat'  //capture wschat errors
	debug 'grails.plugin.wschat' //capture wschat debug 
    error  'org.codehaus.groovy.grails.web.servlet',        // controllers
           'org.codehaus.groovy.grails.web.pages',          // GSP
           'org.codehaus.groovy.grails.web.sitemesh',       // layouts
           'org.codehaus.groovy.grails.web.mapping.filter', // URL mapping
           'org.codehaus.groovy.grails.web.mapping',        // URL mapping
           'org.codehaus.groovy.grails.commons',            // core / classloading
           'org.codehaus.groovy.grails.plugins',            // plugins
           'org.codehaus.groovy.grails.orm.hibernate',      // hibernate integration
           'org.springframework',
           'org.hibernate',
           'net.sf.ehcache.hibernate',
		   'grails.plugin.wschat'  //capture wschat errors
}

```
