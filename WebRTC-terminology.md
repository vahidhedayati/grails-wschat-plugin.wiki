The following information was in **WebRTC BluePrints book** and was the best explaination for the terminologies:

**Session Traversal Utilities for NAT (STUN) **

**Traversal Using Relay NAT (TURN) **



**SDP : Session Description Protocol**

SDP is an important part of the WebRTC stack. It is used to negotiate on-session/media options while establishing a peer connection.

A protocol intended to describe multimedia communication sessions for the purpose of session announcement, invitation and parameter negotiation.

It does not deliver the media itself, but is used for negotiation between peers of various meda types and properties such as options/resolution/encryption, codecs etc.


**ICE and ICE Candidates:**

Interactive Connection Establishment is a mechanism that allows peers to establish a connection. In real life, customers usually don't have a direct internet connection (going via private IP/NAT/Firewalls etc). 

**ICE uses STUN/TURN protocols to make peers establish a connection.**

In most cases, you will use a STUN server, but in some cases the STUN server won't help you get through a firewall or NAT, and establishing a connection to peers will be impossible, for example if both clients are behind a symmetric NAT. In this case, the TURN server can help you.

A TURN server works as a retransmitter between peers. Using the TURN server, all the media data between peers will be transmitted through the the TURN server.

[stunprotocol.org](http://www.stunprotocol.org)

The server is cross-platform and can be used under Windows, Mac OS X, or Linux.


To start the STUN server, you should use the following command line:

```
stunserver --mode full --primaryinterfacex1.x1.x1.x1 --altinterface x2.x2.x2.x2
````

Please pay attention to the fact that you need two IP addresses on your machine
to run the STUN server. It is mandatory in order to make the STUN protocol work
correctly. The machine can have only one physical network interface, but it should
also have a network alias with an IP address that is different from the one we used
on the main network interface.


Multiple Turn/Stun Configuration items:

```
{
 'iceServers':
 [ 
   { 'url': 'stun:stun.l.google.com:19302' },
   { 'url': 'turn:turn1.myserver.com:12345?transport=udp', 'credential': 'UGJKBJHVYT', 'username': '3214234:32324234'},
   {'url': 'turn:turn2.myserver.com:12346?transport=tcp','credential': 'HKJUHBHG','username': '23249:98437'}
 ]
}
```
Stun servers do not have authentication, since there is nothing dangerous or comprising to make a stun server public, it exchanges data between two peers inorder to allow them to connect to each other, consuming very low amount of bandwith.

Turn servers do require authentication and all the traffic between both peers will go through Turn server.

Turn server:

You can download the source codes from 
```
https://code.google.com/p/rfc5766-turn-server/
```

Required libraries:
```
mysqlclient-dev, libevent, libmysqlclient-dev, libevent-dev, and libssl-dev
```

```
./configure
make
make install
```


### Other links


http://www.rtcquickstart.org/ICE-STUN-TURN-server-installation


https://github.com/mozilla/stun-vm


https://github.com/jselbie/stunserver

