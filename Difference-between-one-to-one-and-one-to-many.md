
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
