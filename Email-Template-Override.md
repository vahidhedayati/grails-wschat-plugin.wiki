###Overriding the content of emails sent:

This is set in your Config.grooovy / Application.groovy and the following is what is hardcoded which you can change to your preferred output in mentioned config files.

LiveChat

```
wschat?.liveChatBody="""
Dear ${contactName},
			A live chat request has been made ${now}
			----------------------------------------------------------------------------
			${ccb?.name} 
			Controller: ${ccb?.controller}
			Action: ${ccb?.action}

			They are logged into ${room} with the id of ${thisUser} .
			----------------------------------------------------------------------------

			Please can you go to:
 
			${url}joinLiveChat?roomName=${room}&username=${adminUsername}


			Where the user is waiting for your help 
"""

wschat?.liveChatSubject="You have a live chat ${now} "
```

Chat Room Bookings:
```
wschat.msgbody="""Dear [PERSON],
A request has been made to join chat room ${conference}, scheduled between (${startDate}/${endDate}.
The following members have also been invited ${invites}.

Please book the request in your calendar and click the following link on date/time of booking.
The room will be only be available during set period and a 5 minutes  pre and post schedule date.
Please join chat on [CHATURL]
"""
wschat.subject="You have a chat Scheduled for ${startDate} "
```



