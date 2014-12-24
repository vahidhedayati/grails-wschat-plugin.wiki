### TO BE UPDATED _ NEW FEATURES AND CHANGES TO ALL THIS


If you have watched the last video Video: WsChatClintEndPoint Client/Server Messaging via chat client API, the process explains how values where processed all on back end. To get around this I have implemented an interface to store messages for clients/slaves:

In your config.groovy set this to true:
```
wschat.storeForFrontEnd=true
```

Then you can use something like below java script to gather what is going on, this is using ajax to poll results from processed websocket client/server output.


####server.gsp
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

### Overriding plugin actionMap processor:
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
	public void processAct(Session userSession, boolean pm,String actionthis, String sendThis,
			String divId, String msgFrom, boolean strictMode, boolean masterNode) {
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
		if (pm) {
			//if (strictMode==false) {
			userSession.basicRemote.sendText("${addon}"+sendThis)
			//}
			userSession.basicRemote.sendText("/pm ${msgFrom},${sendThis}")
		}else{
			userSession.basicRemote.sendText("${addon}${sendThis}")
			userSession.basicRemote.sendText("${sendThis}")
		}
       }
}

```

I have overriden the processAct, this is where within plugin it has matched an action to actionMap provided within the call. I went through a lot of work to separate this functionality from deep within messageHandler  back into clientEndPoint and finally into a service now allowing you to expand on what you wish to really do with your defined maps. So to give an example. https://github.com/vahidhedayati/testwschat refer to this project for examples used here.




Alternative method coming soon in next release:
```
<chat:clientWsConnect
user="randomUser2" 
sendType = "event"
event = "some_Event" 
context = "some_Context" 
jsonData = "${myJson }"
aUsers = "['cc']"
/>
```