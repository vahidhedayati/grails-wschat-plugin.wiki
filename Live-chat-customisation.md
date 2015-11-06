
### LiveChat with customised liveChat titleBar and body look.

The two aspects of inactive/active box for a customer chat is configured and controlled via these taglib input attributes. These items are ui aspects and are controlled by java scripts within the code. 

The actual output/content that is displayed is configured via your [css](https://github.com/vahidhedayati/grails-wschat-plugin/wiki/Customise-fonts-chat-output-through-css)

```
<!DOCTYPE html>
<html>
	<head>
		<meta name="layout" content="main">
		<g:set var="entityName" value="${message(code: 'test.label', default: 'testpage')}" />
		<title>Example custom live chat</title>
	</head>
	<body>
	<!--  customising the css styles of client live chat screen -->
	<chat:liveChat user="${params.user?:'test'}" roomName="${params.room?:'test' }"
		inactiveLCTitle="${["background":"#0000ff","color":"yellow"]}" 
		inactiveLCBody="${["background":"red","color":"green"]}"
		activeLCTitle="${["background":"orange","color":"black"]}"
		activeLCBody="${["background":"white","color":"black"]}"
	/>
</body>
</html>
```



Here is the other example where controller is passing map to views and use selects similar thing to above and launches a little more dynamic to demonstrate above:

```
def livechat2() {
		//List colours=['blackyellow','redblack','blackred', 'orangeblack','whiteblack']
		Map colours=[:]
		colours.blackyellow=["background":"black","color":"yellow"]
		colours.redblack=["background":"red","color":"black"]
		
		colours.blackred=["background":"black","color":"red"]
		colours.orangeblack=["background":"orange","color":"black"]
		colours.whiteblack=["background":"white","color":"black"]
		[colours:colours]
		
	}
	def livechat3() {
		Map colours=[:]
		colours.blackyellow=["background":"black","color":"yellow"]
		colours.redblack=["background":"red","color":"black"]
		colours.blackred=["background":"black","color":"red"]
		colours.orangeblack=["background":"orange","color":"black"]
		colours.whiteblack=["background":"white","color":"black"]
		
		def inactiveLCTitle=colours."${params.inactiveLCTitle}"
		def inactiveLCBody=colours."${params.inactiveLCBody}"
		def activeLCTitle=colours."${params.activeLCTitle}"
		def activeLCBody=colours."${params.activeLCBody}"
		println "params are ${params}"
		[colours:colours, activeLCBody:activeLCBody, activeLCTitle:activeLCTitle,inactiveLCBody:inactiveLCBody,inactiveLCTitle:inactiveLCTitle]
	}
```


livechat2.gsp:
```
g:form method="post" action="livechat3">
<label>Select username:</label><g:select name="user" from="${['happy_user','sad_user','silly_user'] }"/>
<label>Select Room</label>
<g:select name="room" from="${['happy_room','sad_room','silly_room'] }"/>

<br>
<label>Select Inactive Title style</label>
<g:select name="inactiveLCTitle" from="${colours.entrySet()}"   optionKey="key" optionValue="key" />

<label>Select Inactive Body style</label>
<g:select name="inactiveLCBody" from="${colours.entrySet()}"   optionKey="key" optionValue="key" />

<br>
<label>Select Active Title style</label>
<g:select name="activeLCTitle"from="${colours.entrySet()}"   optionKey="key" optionValue="key" />

<label>Select Active Body style</label>
<g:select name="activeLCBody" from="${colours.entrySet()}"   optionKey="key" optionValue="key" />

	<br>
<g:submitButton name="LiveChat Me There"/>
</g:form>
```

livechat3.gsp
```
<chat:liveChat user="${params.user}" roomName="${params.room }"
inactiveLCTitle="${inactiveLCTitle}" 
activeLCTitle="${activeLCTitle}"
inactiveLCBody="${inactiveLCBody}"
activeLCBody="${activeLCBody}"
/>
```