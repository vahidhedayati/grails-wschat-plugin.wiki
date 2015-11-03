7. [Video 1.23 Add Live chat to your grails application](https://www.youtube.com/watch?v=VrvJNPQ-K7M)

8. [Video 1.23-SNAPSHOT1 Live chat Logs BOT Artificial Intelligence and more](https://www.youtube.com/watch?v=fUIckOntais)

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


###Making your own button
which is what the first call is doing insecurely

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
