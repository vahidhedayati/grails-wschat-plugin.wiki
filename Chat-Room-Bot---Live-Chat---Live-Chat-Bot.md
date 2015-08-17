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

