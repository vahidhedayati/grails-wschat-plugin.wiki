
# Version info
```
1.30:  #20 Fixed pagination issue around users. Fixed the UI of modalbox - 
       Expanded to full screen nicer colours.
       Fixed repeated userList menu to use 1 menu for all iterations. Neat!
       Added Delete functionality to the user listing menu option:
         This now removes a user from ChatUser and all of its connected tables
         and removes user from springSecurity. (This had been asked for previously)

1.29: merged Grails 3 codebase back into two - introduction a new look and all the features up to 3.0.12 of grails 3 plugin including spring security. Fixed issue #19


1.28: Removed Auto complete ajax and added boSelecta. I had not considered the extra functionality around email
      calls done around auto complete. Could have been fixed but lazy and rolled back on later snapshot of 1.28.


1.27: Live chat tweaks and ui updates
1.26: il8n support started with il8n.gsp to help you decide to label things.
              Live chat bot monitoring added. New look with bootstrap menu bar
              fixed video box, only webcam status was removed now any item file/rtc etc will clear 
              status when closed. 
              usermenu.js has been re-written and repetitive html generation removed.
              lots more can't recall.

              May have a bug with socket connection url. it complained as it is now under 3.. 

1.25: Released livechat alternative where 1 admin can talk to multiple end users, no bot in this model.

1.24-SNAPSHOT3 : UI - gsp / stylesheet updates. Added navbar items so rooms and users/friend list will appear as toggle buttons under smaller screens i.e. phones.
 
1.24-SNAPSHOT2 : A few new issues were introduced after adding chat bot to main chat rooms.
     > User were repeatedly asked for the name/email. This is now fixed.
     > Previously Entire socket client processing service relied on consistent DB lookups
     > to verify users/admin.
     > New chatBotBean introduced and upon first hit of a user/admin their details are rounded up
     > and stored as bean object and then bound to chatBots Websocket session
     > This now means major relief for your DB being hammered by chatBot.
     > Bot simply looks up bean to get required user info
    
3.0.3 / 1.24-SNAPSHOT1  : Added Chat BOT to main chat rooms, configurable in config.groovy added badWords
Fixed liveChat issues under grails 3 - actual liveChat email page not working - fixed.
Fixed liveChat and normal chat user logs that were not appearing under grails 3 (template rather than view rendering was the issue)
Sorted out issues with chat content scrolling to the bottom.

1.24 : Added Chat Bot to main room - major changes to wsChatProcess service - lots missing now covered in snapshot1.

3.0.3 / 1.23-SNAPSHOT2  : Improved BOT DB query it now looks up entire sentence as it is, then as a like. Finally takes sentence and makes terms per word added to the last so making a larger and larger sentence to match user input and looks up each variant as usual and as a like lookup. All happing in one DB query.

3.0.3 / 1.23-SNAPSHOT1  : Added logs to live chat, Added Artificial Inteligence (AI), so that the bot who auto joins the user can answer queries that are then mapped on your application. Added View Live Log requests / logs to the admin menu. (logs view does not appear to pop up/work properly under grails3, maybe its just my test app)


3.0.3 / 1.23  : Release of LiveChat feature for your grails application, yes now your grails can easily incorporate this plugin feature to allow your customers/clients to have a live chat with your staff. You need minor configuration and when someone wants to chat on any page of your site an email is sent to the group of users and or master user to go and join that user in that specific dynamic chat room.

3.0.3 / 1.122-SNAPSHOT1 : Further tidyup of groovy tictactoe files, removal of jackson libraries. 
        Capturing of existing played square and added as modal box alert rather than ending game
        Fixed webcam feature which appears to been broken for a very long time.
        Added endgame and I wish I hadn't started on it, it doesn't do much at the moment.

3.0.3 / 1.22 : Added play again feature to tictactoe, tidyup of some of the existing code for it.
1.21 :  Fixed issue with Friends list with new multi room map.
         Added TicTacToe Websocket game as a menu option. Although the modalbox pop up messages 
         does not appear to be working and relates to bootstrap earlier version used which has also
         been added but needs extra work to get it working better.

1.20                https://github.com/vahidhedayati/grails-wschat-plugin/issues/7 - Added support for 
                    multi room login. One user can log in multiple times to different rooms. User can not 
                    log into a room that their already in.
                    dbSupport check - removed - no DB no chat this was something I been meaning to remove

1.19                ported over changes put in for 1.19 on grails2, in short js split, gives more control 
                    over loading bootstrap jquery jquery-ui and you can now call via taglib your own
                    style of menus. Introduction of validation beans to cut back on repetition.

1.18-SNAPSHOT2      Issues with implementation below, further tidyup to fix actual issue allowing 
                    customised usermenu.js

1.18-SNAPSHOT1      Added usermenujs="something.js" and wschatjs="somethingelse.js" as an input featuer
                    for <chat:connect call. usermenujs is actually processMessage function of websockets
                    and most of which is the chat menu that end users see/control.
                    https://github.com/vahidhedayati/grails-wschat-plugin/issues/5#issuecomment-117838803

1.18                Issue with loadAdmin options - first hit to page caused an error
                    userSession.setMaxBinaryMessageBufferSize(1024*512)
		    userSession.setMaxTextMessageBufferSize(1000000)
                    values set correctly in wsCam - under grails 3 was causing heap dumps
                    with experimental values put in previously


1.17-SNAPSHOT1      Mediastreaming enabled but has not worked for me personally, might do for someone else. 
                    Only supports .webm files.
                    firefox
                    about:config
                    media.mediasource.enabled = true

                    screen casting for Chrome
                    chrome://flags
                    enable screen capture support in getusermedia()
                    HTTPS is MANDATORY for screen casting
                    Chrome will ask 'Do you want <web site name> to share your screen? - say YES
                    firefox show what shared by chrome but FF doesn't share crseen itself 
                    (transmits just video from cam)
                    Or run
                    chromium-browser --allow-http-screen-capture --enable-usermedia-screen-capturing


1.17-SNAPSHOT  : Issue with webcam/av functionality since 1.16 new hashMap had wrong value for user.
                 Added media streaming support but since it is giving me issues have not made it 
                 available as an option. wschat/sendmedia?room=masteruser but not working        

1.17           : Added file sharing functionality, which users websockets/webrtc to let users send files.
                 wschat/sendfile?room=masteruser which gets wrapped in jqurey-ui-videobox

1.16           : Changed from Sets to concurrenthashMaps. Reintroduction of interfaces for concurrentHashMap.

1.15           : Removal of interfaces - moved interface configuration items into wschatConfService
                 Broken javascript for friends_av - friends who had webcam on would disappear off the list
                 - fixed

1.14-SNAPSHOT1 : debug options added to configuration - end user can enable debugging by enabling option

1.14-SNAPSHOT : wschat.send.userList='no added - so no users sent 

1.14           : Issue with user logout, throwing stack trace and not updating user list. Fixed.

1.13-SNAPSHOT2 : Added extra config.groovy option : wschat.send.userList='no'

1.13-SNAPSHOT1 : Issue with wschat.add.appName='no', not being passed via main controller call
 
1.13           : Release of friends list and offline messaging feature.

1.12           : Chat room bookings for multiple participants
                 Persist messages to DB override config required

1.11-SNAPSHOT4 : WebRTC Screen sharing now available - works only on chrome - no extra 
                 plugins required.
                 Enhancements needed to make it full screen etc.
                 Quite a few bugs around webcams/profiles all fixed.
    
1.11-SNAPSHOT3 : Issue with snapshot-1 did not close javascript tag in gsp. Thanks to MoniMan.

1.11-SNAPSHOT2 : Fixed/completed client/server from frontend websocket+backend overrides + video released
                 Derived from conversation in : https://github.com/vahidhedayati/grails-wschat-plugin/issues/3
                 A big thank you Victor Terra Ferrão for all of his contributions to this release.
                 I have reused a load of his code to make new clientwebsocket service.


1.11-SNAPSHOT1 : Added feature to disable appName from config.groovy

1.11-SNAPSHOT : basic functionality for websocket from backend to frontend call

1.11 -	wschatClient EndPoint/Services/taglibs added, includes documentation + videos
        Added theme changing buttons and functionality to _chat.gsp

1.10-SNAPSHOT - Back to synchronizedSet again, removed iterator calls and called .each instead,
				Tidy up of nested loop call of sendusers.
				 
1.10 - As a result of 1.9 webcam was broken, function moved to chatUtils.
	 	chatroomUsers and camsessions change from Set to Collection.
	 	synchronized added around all iterators.
	 	 
1.9	- Moved code out of extended class to Grails services. 

1.8-SNAPSHOT2 : Fancier method user can now enable/disable joiners/leavers in their config.groovy

1.8-SNAPSHOT1 : commented out leavers send block
1.8-SNAPSHOT : https://github.com/vahidhedayati/grails-wschat-plugin/issues/3
1.8 -	Added withTransaction to all DB calls, to fix issue with 2.4.4 apps. 
		Added some wrappers to enable backward compatibility for hibernate to BuildConfig/DataSource.
		
1.7 -	Issue with 1.6 in prod - a fix put in for 1.7

1.6 -	Tidy up - removal of Holders.config - removed _Events.groovy listener added to plugin descriptor.

1.5 - 	Minor stuff - disabled extra dependencies, fixed 
		chat message double echos for user sending msg.
		
1.4 - 	TicTacToe gsp pages causing issues - removed until I have
		some time to port it over.
1.3	-	uivideobox issues in 1.2 with reload page - fixed. Media disconnects upon user pressing X.
		So potential other streams should continue to work.
		Tidy up of various JS methods/calls.
		
1.2 -	Issues in 1.1 with private messaging - fixed
		2 close buttons added to PM boxes.
		Dark black or first X will hide PM.
		Last on the right or white X removes PM box and its content.
		This is useful if user enables cam, using this close method upon next
		- PM Play button to watch cam/webrtc is shown.
		For now given up attempts to unload getUserMedia upon closing ui.videobox
		hack added to jquery.ui.videobox Line 162 to window reload in order to cut off
		any user media. This now means if user cuts off own cam any cams viewed 
		will be lost since page is reloaded.
		
		
1.1 - 	Tidy up of rushed out 1.0 release - stun server introduced as config override.
		Fixed up enable rtc/webcam to broadcast correct type.
		Friend/user can now choose correct mode as per broadcast method webcam/webrtc.
		Issues with camuser/camusername logic fixed.
		
1.0 -	Managed to get webrtc now working. User can enable older webcam method or
		enable webrtc where audio/video streaming happens using html5 webrtc via 
		websockets to exchange SDP information.
		On this specific release the stun server will be defaulted 
		to :stun.l.google.com:19302 (found in client.js work of Felix Hagspiel)
		On the next release I want to give this configuration over to enduser
		
		
0.23 -  Tidy up - hope nothing breaks.
0.22 -	Issue with send pm on user sending pm. It send pm but displayed username as msg -fixed.
		Lots of issues around viewing webcam - clashing with ui.chatbox - a hack has been put in,
		read known issues above.
		Video play button now only appears in the pm box if remote user has cam enabled.
		This loads up two types of chat boxes one with the new style buttons if the user has a cam,
		standard chatbox if no cam - this needs more work really a big mess.
		Multiple requests to view the same cam should no longer happen. 
		I think pm/video is now functioning without issues, can start to focus on audio for 0.23.
		
0.21 -	Got a bit messy - need a clean up soon. Changes are:
		Webcam view/send now moved within page so ui.chatbox extended and ui.videobox created.
		ui.chatbox changed now includes play button - this needs a tidy up should not show when no cam.
		new taglib call added documented above.
		calls to controller from index page was not working in production - tidy up of gsp/calls.
0.20 -	Issues with PM introduced in 0.19 tidy up - now fixed.

0.19 - 	Webcam fixed working/tested in firefox/chrome. Both show camera from either 
		broadcasting. stopped user logging on twice into chat.
		Webcam support functional
		
0.18 - 	Rooms added, configurable via Config.groovy +/or Database - which admin 
		can do via front end.
		Webcam support added - using websockets and html5 getUserMedia. 
		Although very flakey - 
		seems to send/receive on chrome. Can send on firefox and be recieved on 
		Chrome clients. 
		
0.17 - 	Issue with profiles/birthDate fixed (tested under mysql). pluginbuddy ver updated.
		dbsupport check added around all DB calls in endpoint.

0.16 - 	Appears to be issues with pluginbuddy returning resources - returns assets fine..

0.15 -	Changed session.user to session.wschatuser - to stop any conflicts with 	
		existing application session information.
		Documentation on custom calls updated in wiki to show how to use 
		session.wschatuser since this is now a requirement in order to use profile 
		features.
		Dot/Space seperated usernames changed to _  before setting wschatuser 
		session value to ensure chatuser matches what further checks expect.
		
0.14 - 	Bug fixes. new videos. 

0.13 -	User profile modalbox feature added.
		User can upload many images which appears on their profile. 
		(Last 5 uploaded shown)
		
0.12 - 	modalbox added with admin menu addition to each user hover options.
		Banning user pops open modalbox where you define the period as admin to 
		ban end user for. 
		Ban/Kick users added as additional drop downs to admin users.
		 
0.11 -	DBsupport by default turned on 
		Tidy up of javascript call created new wschat.js
		Tidy up of friends/block list wrapped around dbcheck on endpoint.
		
0.10 - 	MaxIdleTimeout value defined in overrides as timeout,
		by default endless chat users connections
		DB tables added, user can now:
		Block/unblock another user from pms.
		Add/remove a friend
		Admin privilages added. - /kickuser username as admin will kick out user
			 

0.9 - 	Tidy up of gsp pages - added pluginbuddy - cleaned up gsp display calls 
		for backwards compatibility.
		revisit of css for chat area which was not working well
		Last version of basic chat with no DB relations.
		
0.8 - 	Tidy up - removed html generation from EndPoint.
		Html generated within javascript parsing json values.
		Removed unnecessary js file.
		 
0.7 - 	Basic chat with private messaging using jquery-ui.chat popups now fully 
		functional. 
		Issue with long sentences in main room extending room width fixed.
		Issue with pop ups closed not re-opening fixed.
		Issue with multiple PM's overlapping - fixed.
		
		
0.6 -	Issues with pm boxes showing wrong name on response - fixed. 
		clicking send will no longer repeat sending blank response.
		Leave broadcasts not working fixed.
		logins with a space changed to underscore to allow javascript div calls
		html encoding added to user input so that it does not update page with raw html.
		Spaces between pm boxes dabbled not fixed yet..
		 
0.5 - 	Local tests for pm on 0.4 was working :( unsure why not via plugin

0.4 - 	Private message in pop up boxes using jquery-ui.chatbox. Still needs work on further releases.

0.3 - 	Private messaging added:  EITHER /pm username,message |  OR /pm username message
		Users list converted from textarea to html div element - easier to set up 
		functions to interact with users logged in. i.e. to create links to pm etc..

0.2	- 	Tidy up of javascript - additional checks enter auto submit - 	
```