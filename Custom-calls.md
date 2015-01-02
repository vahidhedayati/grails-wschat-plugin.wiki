#### Custom calls

1. [custom calls from authenticated user to chat plugin](https://github.com/vahidhedayati/grails-wschat-plugin/wiki/Merging-plugin-with-your-own-custom-calls)

2. Simpler method using taglib:
```gsp
<div id="homeBox">
<g:if test="${!session.user }">
	<g:render template="/auth/loginForm" model="[did: 'homeBox']"/>
</g:if>
<g:else>
	<chat:connect chatuser="${chatuser}" room="${room }"/>
</g:else>
</div>
```

If you wanted you could just call :
```gsp
 	<chat:connect chatuser="${chatuser}"/>
```
Above would go through your logics and assign default room to the user.

### Full input for taglib:

Where profile can be any or all those values:
```gsp
<chat:connect 

chatuser="${chatuser}"
room="your_room"
template="/path/to/override/plugin/template/file"

profile="[email: 'something@domain.com', firstName:firstName, middleName:middleName, lastName:lastName, age:age, birthDate:birthDate, wage:wage, email:email, homePage:homePage, martialStatus:martialStatus, children:children , gender:"Male/Female"]"
/>
```