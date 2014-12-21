####server.gsp
```
<chat:clientConnect
user="masteruser" 
receiver="clientuser"
strictMode="false"
masterNode="true"
divId="myNode"
message="hi this is an automated websocket SERVER message"
actionMap="['do_task_1': 'performed_task_1', 'do_task_2': 'performed_task_2', 'do_task_3': 'performed_task_3', 'close_my_connection': 'close_connection', 'list_domain': 'testwschat.userbase']"
/>
-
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
		if (masterNode) {
			addon="[PROCESSED]"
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

I have overriden the processAct, this is where within plugin it has matched an action to actionMap provided within the call. I went through a lot of work to seperate this functionality from deep within messageHandler listener back into clientEndPoint and finally into a service now allowing you to expand on what you wish to really do with your defined maps. So to give an example. https://github.com/vahidhedayati/testwschat refer to this project to above path and I will get it to list some domain object from back within the actual app to the screen.