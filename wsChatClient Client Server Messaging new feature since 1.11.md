
[Video: Client/Server Messaging part 1](https://www.youtube.com/watch?v=zAySkzNid3E)

[Video: Client/Server Messaging part 2](https://www.youtube.com/watch?v=xagMYM9n3l0)


# Client Server Messaging explained.
Since 1.11 you can use newly added features of websocket client from within the plugin to interact with the actual backend chat server a little bit like chat bots, instead you can use this feature as a powerful way of transmitting messages between clients/servers where clients could be anything from your smart phone to servers being websites that have a hidden websocket listener for clients. Client could have a selection box that triggers different server interactions.

# Types of messaging / controlling flow 
You can either send messages in an automated way using maps or events. You can intercept messaging by overriding either backend calls or front end calls. You can decide if your front end is another websocket user or if you do not have websocket for front end with either no knowledge of backend or using polling to check what is going on.
 
### Taglib call methods:
```

<chat:clientWsConnect ../>

<chat:clientConnect ../>
```

The WsClient differs and allows events, both use different implementations of client websocket.

#### clientWsConnect
Sender: (Server or MasterNode)
Controller action for below tag lib gsp page:
```
def eventPage() {
		def myJson = new JsonBuilder()
		myJson {
				delegate.clearPage "true"
				delegate.myProcess "default"
		}

		[myJson: myJson]

	}
```

eventPage.gsp:
```
<chat:clientWsConnect
user="eventUser"
frontenduser="true"
sendType = "event"
event = "some_Event"
message="abc"
context = "some_Context"
jsonData = "${myJson}"
receivers = "['eventUser2', 'cc']"
/>
```

Receiver: (Slave or Client)
```
<chat:clientWsConnect
user="eventUser2"
frontenduser="true"
sendType = "event"
event = "some_Event"
message="abc"
context = "some_Context"
sonData = '{"content": {"command": "flipflop", "arguments": "Hey why do you want flipflops?" }}'
receivers = "['eventUser', 'cc']"
/>
````

The above is sending messages to viceversa + user cc which was me testing. it is sending an event to each other. frontenduser="true" means it generates a front end user via websockets i.e. 2 connections per user.



#### clientConnect using FrontEnd User (non polling)

Server(Master):
```
<chat:clientConnect
user="masteruser"
receivers = "['clientuser']"
strictMode="false"
masterNode="true"
frontenduser="true"
divId="serverNode"
message="hi this is an automated websocket SERVER message"
actionMap="['do_task_1': 'performed_task_1', 'do_task_2': 'performed_task_2', 'do_task_3': 'performed_task_3', 'close_my_connection': 'close_connection', 'list_domain': 'testwschat.userbase']"
/>
```

Client: (Slave)
```
<chat:clientConnect
user="clientuser"
receivers = "['masteruser']"
message="do_task_1"
strictMode="false"
frontenduser="true"
masterNode="false"
divId="myNode"
actionMap="['performed_task_1': 'do_task_2', 'performed_task_2': 'do_task_3', 'performed_task_3': 'close_my_connection' ]"
/>
```

#### Overriding frontend actions:
[_process.gsp](https://github.com/vahidhedayati/grails-wschat-plugin/blob/master/grails-app/views/wsChat/_process.gsp)
Copy raw content of this file into your own application as a gsp template so _myprocess.gsp in some folder.
In your taglib calls above add:
```
template="/path/to/new/template/myprocess"
```

Change what needs to change in the javascript world of your websocket connection.


### Overriding plugin actionMap processor:

[WsClientProcessService.groovy](https://github.com/vahidhedayati/grails-wschat-plugin/blob/master/grails-app/services/grails/plugin/wschat/client/WsClientProcessService.groovy)

Within your application grails-app/conf/spring/resources.groovy:
```
import grails.plugin.wschat.myclient.MyChatClientService


// Place your Spring DSL code here
beans = {
	wsChatClientService(MyChatClientService)
}

```

Within your application grails-app/services/grails/plugin/wschat/myclient/MyChatClientService.groovy:
```
package grails.plugin.wschat.myclient

import grails.plugin.wschat.client.WsChatClientService

import javax.websocket.Session



public  class MyChatClientService extends WsChatClientService {
        @Override
        public void processResponse(Session userSession, String message) {
         // Copy and paste all of its content and modify append what you need
        }

        // In below example the println's have been enabled 

	@Override
	public void processAct(String user, boolean pm,String actionthis, String sendThis,
			String divId, String msgFrom, boolean strictMode, boolean masterNode) {
			Session userSession=wsChatUserService.usersSession(user)
			
		String username = userSession.userProperties.get("username") as String
		
		String addon="[PROCESS]"
		
		def myMap=[pm:pm, actionThis: actionthis, sendThis: sendThis, divId:divId,
			msgFrom:msgFrom, strictMode:strictMode, masterNode:masterNode ]

		if (masterNode) {
			addon="[PROCESSED]"
			if (saveClients) {
				clientMaster.add(myMap)
			}
		}else{
			if (saveClients) {
				clientSlave.add(myMap)
			}
		}
		
		
		
		
		/* SETTING CUSTOM ACTION*/
		if (masterNode) {
			if (actionthis== 'do_task_1') {
				// TODO something on master node that has mappings to do_task_1
				println "something on master node that has mappings to do_task_1 TASK1"
			}else if (actionthis== 'do_task_2') {
				// TODO something on master node that has mappings to do_task_2
				println "something on master node that has mappings to do_task_2 TASK2"
			}else if (actionthis== 'do_task_3') {
				// TODO something on master node that has mappings to do_task_3
				println "something on master node that has mappings to do_task_3 TASK3"
			}
		}

		
		
		/*
		 * Fancy block to not start client transmission 
		 * until it finds its own name _frontend logged in
		 *  This way server/client transaction can happen with no issues
		 */
		
		if ( masterNode == false ) {
			boolean found = wsChatUserService.findUser(user+frontend)
			int counter=0
			if (found==false) {
				while (found==false && (counter < 3) ) {
					sleep(600)
					found = wsChatUserService.findUser(user+frontend)
					counter++
				}
			}
		}
		
		//println " ${msgFrom} ${sendThis}"
		
		if (pm) {
			//if (strictMode==false) {
			//chatClientListenerService.sendMessage(userSession, "${addon}${sendThis}")
			//}
			chatClientListenerService.sendPM(userSession,msgFrom,sendThis)
		}else{
			//chatClientListenerService.sendMessage(userSession, "${addon}${sendThis}")
			if (strictMode==false) {
				chatClientListenerService.sendMessage(userSession, "${addon}${sendThis}")
			}	
		}
	}
```

I have overriden the processAct, this is where within plugin it has matched an action to actionMap provided within the call. I went through a lot of work to separate this functionality from deep within messageHandler  back into clientEndPoint and finally into a service now allowing you to expand on what you wish to really do with your defined maps. So to give an example. https://github.com/vahidhedayati/testwschat refer to this project for examples used here.



#### clientConnect Polling method:
If you have watched the last video Video: WsChatClintEndPoint Client/Server Messaging via chat client API, the process explains how values where processed all on back end. To get around this I have implemented an interface to store messages for clients/slaves:

In your config.groovy set this to true:
```
wschat.storeForFrontEnd=true
```

Then you can use something like below java script to gather what is going on, this is using ajax to poll results from processed websocket client/server output.


server.gsp
```

<chat:clientConnect
user="masteruser" 
receiver="clientuser"
strictMode="false"
masterNode="true"
divId="serverNode"
message="hi this is an automated websocket SERVER message"
actionMap="['do_task_1': 'performed_task_1', 'do_task_2': 'performed_task_2', 'do_task_3': 'performed_task_3', 'close_my_connection': 'close_connection', 'list_domain': 'testwschat.userbase']"
/>
-
<div id="serverNode">
</div>

<div id="showMasters">
</div>
<div id="masterList">
</div>

<g:javascript>
function getOnline2() {
	var sb = [];
	
	$.getJSON('${createLink(controller:"wsChatClient", action: "masterList")}',function(data){
		sb.push('<table>');
		var divId='';
		data.forEach(function(entry) {
			var actionThis=entry.actionThis;
			var sendThis=entry.sendThis;
			var divId=entry.divId;
			var msgFrom=entry.msgFrom
			sb.push('<tr><td>\n');
			sb.push(actionThis+'</td><td>'+sendThis+'</td><td>'+msgFrom+'</td></tr>\n');
			
		});
		sb.push('</table>');
		$('#masterList').html(sb.join(""));			
	});
}

function getOnline() {
	<g:remoteFunction controller="wsChatClient" action="showMasters" update="showMasters"/>
}
function pollPage() {
	getOnline();
	getOnline2();
	setTimeout('pollPage()', 5000);
}
pollPage();
</g:javascript>
```

####client.gsp
```
	
<chat:clientConnect
user="clientuser" 
receiver="masteruser"
message="do_task_1"
strictMode="false"
masterNode="false"
divId="myNode"
actionMap="['performed_task_1': 'do_task_2', 'performed_task_2': 'do_task_3', 'performed_task_3': 'close_my_connection' ]"
/>
-
<div id="myNode">
</div>

<div id="slaveList">
</div>
<g:javascript>
function getOnline() {
	var sb = [];
	
	$.getJSON('${createLink(controller:"wsChatClient", action: "slaveList")}',function(data){
		sb.push('<table>');
		var divId='';
		data.forEach(function(entry) {
			var actionThis=entry.actionThis;
			var sendThis=entry.sendThis;
			var divId=entry.divId;
			var msgFrom=entry.msgFrom
			sb.push('<tr><td>\n');
			sb.push(actionThis+'</td><td>'+sendThis+'</td><td>'+msgFrom+'</td></tr>\n');
			
		});
		sb.push('</table>');
		$('#slaveList').html(sb.join(""));			
	});
}
function pollPage() {
	getOnline();
	setTimeout('pollPage()', 5000);
}
pollPage();
</g:javascript>

```

#### client connect send + auto disconnect
```
<chat:clientConnect
user="randomUser" 
message="haha I am just a random client sending a message and disconnecting"

autodisco="true"
strictMode="false"
/>
```

#### Full clientConnect tag lib:
```
<chat:clientConnect
user="clientuser" 
message="do_task_1"

//optional
receiver="masteruser"
actionMap="['performed_task_1': 'do_task_2', 'performed_task_2': 'do_task_3']"
strictMode="false"
room = "someroom"
hostname= "wschathostname"
appName="your_appname"
autodisco="true"
masterNode="false"
/>
```