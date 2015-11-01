7. [Video 1.23 Add Live chat to your grails application](https://www.youtube.com/watch?v=VrvJNPQ-K7M)

8. [Video 1.23-SNAPSHOT1 Live chat Logs BOT Artificial Intelligence and more](https://www.youtube.com/watch?v=fUIckOntais)

9. [Video 1.24 Chat BOT now working in chat rooms, returning responses and banning/kicking users](https://www.youtube.com/watch?v=jUm7QrQhpTk)

10. [Video 1.25/3.0.4 LiveChat (1 room multiple users with 1 admin interacting with all) ](https://www.youtube.com/watch?v=udbOq6fiD9o)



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

#### 1.24 One-To-One Live chat:
```gsp
<chat:customerChatButton user="${session.user}"/>
<!-- OR -->
<chat:customerChatButton />

```
To access the actual popup chat directly through your own calls you need to have a method of calling a gsp that renders this tag:

```gsp
<chat:customerChat />
<chat:customerChat user="${params.user}" />
<chat:customerChat user="${params.user}" roomName="${params.room }" />
<chat:customerChat user="${params.user}" roomName="${params.room }" name="Users actualName"/>
<chat:customerChat user="${params.user}" roomName="${params.room }" name="Users actualName"  emailAddress="users@email.com" />
```

#### 1.25 Many-To-One Live chat:
```gsp
<chat:liveChat />
<chat:liveChat user="${params.user}" />
<chat:liveChat user="${params.user}" roomName="${params.room }" />
<chat:liveChat user="${params.user}" roomName="${params.room }" name="Users actualName"/>
<chat:liveChat user="${params.user}" roomName="${params.room }" name="Users actualName"  emailAddress="users@email.com" />
```

If  user is not defined it will default their username to be Guest{sessionID} so their username will default to something like: GuestH5d4F9SDF943JGFHSD9DS  

With the two methods above liveChat and customerChat, these both directly load up the popup live chat window.


When this is passed to the [liveChat tagLib:](
https://github.com/vahidhedayati/grails-wschat-plugin/blob/master/grails-app/taglib/grails/plugin/wschat/WsChatTagLib.groovy#L202)
```
ChatCustomerBooking ccb = wsChatBookingService.saveCustomerBooking(bean)
```

That uses details will now also include their name and their email address stored on the  ChatCustomerBooking DB table. 

As I mentioned those two fields are what the BOT collects on the older/existing liveChat system.

You could do the same trick with 
```
<chat:customerChat user="${params.user}" roomName="${params.room }"
  name="Users actualName"  emailAddress="users@email.com" />
```

And it would have the same effect. In the case of customerChat where it has a BOT. The BOT would then return: you are an existing user how can I help you.....

####Differences between One-To-One and Many-To-One.

### One-to-One <chat:customerChat ...
-----------------------------
One-To-One was the original idea developed, the process flow is as follows:

> User triggers a customerChat request and would really require to join a randomly generated roomName.

> The user joins the room and at the same time a clientSide BOT is created and sent to the room

> If the users details already exist in ChatCustomerBooking then, bot suggests that it knows of the user and returns how it can help the user.

> If user inputs information it will try to match it against ChatAI table and return a response - The liveChat system is not tuned into BadWords. So if they type in rude text they will not be kicked off.

> If the user is unknown and the configuration items below has been configured to ask user questions

> the bot would then ask for users name/email upon response from user it would validate email.

> If email does not appear to be valid user will be repeatedly asked for their email and BOT will just pester with that 

> Meanwhile regardless of if user was existing / has validated or still has invalid email an email has been triggered to the admin group to ask them to come and join this user in the live chat session.

The process is one 2 one, the messages sent from the main chat window would only be sent to end user since we are expecting 1 chat room per live chat request/transaction.

Please review [Email Notifications](https://github.com/vahidhedayati/grails-wschat-plugin/wiki/Email-Notifications)


### Many-to-One <chat:liveChat ...
-----------------------------

liveChat is a new taglib created from a concept discussed [Issue 9](https://github.com/vahidhedayati/grails-wschat-plugin/issues/9#issuecomment-152144013)

The principal difference is that the admin can be in one room where multiple users in that room message in the room but only receive messages bound for them back.

How it works was by implementing a message converting system where by an end users message appears as a private Message for the admin user(s) and the admin's reply is then sent but checked for originating sender and only responded to their chat screen.

Process is as follows:

> User triggers a liveChat request and would really be their username/or random if you have none so don't provide it, but designated to probably 1 room or possibly multi rooms if you have multiple admins monitoring different designated rooms.

> Upon triggering, if there is already an admin member in live Chat the user is notified and they can type their message.

> If there is no admin, their input area and send button are disabled and they are told to wait for a member of staff.

> When member of staff joins the end uses is informed and their input area/send button is activated.

> When user messages the users message is converted to /lc which is a rewrite of /pm. This gets sent to Admin as a Private Message and pops up like a pm as seen on existing chat Private messaging.

> When admin responds the message is then checked against who send admin the message and the websocket client is found through their username in that room and sent the message back on their main chat screen.

> liveChat tag has muted all joined/left room messages since in this model many users can share the same room but they should not know that they are all actually in that 1 room. Don't give the game away right..


So it converts the chat screen message to PM and then from PM back to chat screen message.

Meanwhile the moment the user clicked liveChat an email was triggered to the admin group to ask someone to come and help them

The process is many 2 one, the messages sent from the main chat window of the admin interface would actually then be a broadcast to all end users connected in that liveChat room. Since we are expecting many users to one chat room, the rules to send messages back should ensure the admin always uses LIVECHAT PM window.

There is also an additional liveChat PM added to the list of options that appears under a given chat room user for the admin interface of liveChat.


Please review [Email Notifications](https://github.com/vahidhedayati/grails-wschat-plugin/wiki/Email-Notifications)

### New LiveChatRooms in admin cog option

As part of 1.25 3.0.4 release under the main chat window when an admin user logs into chat, they should see a cog above the chat room. In the cog you will see live chat rooms. Clicking this will show if there are any active live chat request with X or Tick to show if a member of staff/admin is already in that room.



### Chat Bot in main chat rooms:
```groovy
wschat.enable_Chat_Bot=true
wschat.enable_Chat_AI=true
wschat.enable_Chat_BadWords=true
```


### LiveChat configuration options

```groovy
wschat.liveChatAssistant='assistant' // the chat client assistant name.. so if userx requests chat .. userx_assistant = this what this is . 
wschat.liveChatPerm='admin'  // this is the group of users that livechat belongs to and if those uses have an email address in profile they will also be emailed

/* 
* These 3 fields config items are useful for me
* as developer who fires up new apps to test.
* I can set a default hardcoded admin user to 
* auto email with live chat request
* Not recommended for your use simply because
* if defaultperm is set to anything than admin 
* this process will likely fail when hardcoded admin
* attempts to join the actual live chat
* -----------------------------------------------------------------
* Remember when this hard coded joins the first chat room
* they will also be added to the ChatUserDB as part of their login
* So its best just to configure your BootStrap to add admin members
* and assign them with an email from when your app starts up.
*/
//wschat.liveContactEmail='youremail@gmail.com' // this is the hard coded live chat email 
//wschat.liveChatUsername='masterv'  // this is the nickname upon them joining a live request
//wschat.liveContactName='Mr V'  // this is the person that email title is set to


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
[Additional information on liveChat](https://github.com/vahidhedayati/grails-wschat-plugin/wiki/liveChat-Additional-info)

[Adding admin accounts to bootstrap and configuring email](https://github.com/vahidhedayati/grails-wschat-plugin/wiki/Creating-admin-accounts)