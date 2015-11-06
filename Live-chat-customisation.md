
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