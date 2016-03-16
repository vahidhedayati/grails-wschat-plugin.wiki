Version Information for grails 3:

```
3.0.16: #20 Fixed pagination issue around users. Fixed the UI of modalbox - 
       Expanded to full screen nicer colours.
       Fixed repeated userList menu to use 1 menu for all iterations. Neat!
       Added Delete functionality to the user listing menu option:
         This now removes a user from ChatUser and all of its connected tables
         and removes user from springSecurity. (This had been asked for previously)

3.0.15 #19 Issue reported around overlapping pm boxes on grails 2 - merged codebase of 3 with 2 and
        a user spotted issue in wschat.js. Fixed the issue as well as fixed wss support for tictactoe.

3.014: #17 added wss support so you can now connect using wss://hostname:8443 - 
       bot does not appear to work with ssl (take a look at my ssl wiki), 
       if anyone manages to get bot working let me know.
3.0.13:  Secure websocket wss:// now supported. Refer to https://github.com/vahidhedayati/grails-wschat-plugin/wiki/3.0.13---wss-secure-connection

3.0.12:  Build of plugin to work with grails 3.1.1

3.0.11:  Spring seucrity fixed and working

3.0.10:   Spring security feature added in 3.0.9 did not work well in production. 
Now fixed and tested in production.  Refer to https://github.com/vahidhedayati/grails-wschat-plugin/blob/master/grails-app/conf/application.groovy  
Copy contents of that file to local apps application.groovy and enable this 
 wschat.enableSecurity='false' and set to true if you wish to 
enable spring security on your app for the chat segment.

3.0.9:    Added spring security please refer to config changes and creating admin accounts
3.0.8

3.0.7

3.06 

3.0.5 / 1.26: il8n support started with il8n.gsp to help you decide to label things.
              Live chat bot monitoring added. New look with bootstrap menu bar
              fixed video box, only webcam status was removed now any item file/rtc etc will clear 
              status when closed. 
              usermenu.js has been re-written and repetitive html generation removed.
              lots more can't recall

3.0.4 / 1.25: Released livechat alternative where 1 admin can talk to multiple end users, no bot in this model.
3.0.3 / 1.24-SNAPSHOT3 : UI - gsp / stylesheet updates. Added navbar items so rooms and users/friend list will appear as toggle buttons under smaller screens i.e. phones.

3.0.3 / 1.24-SNAPSHOT2 : A few new issues were introduced after adding chat bot to main chat rooms.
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


3.0.3 / 1.23-SNAPSHOT2  : Improved BOT DB query it now looks up entire sentence as it is, then as a like. Finally takes sentence and makes terms per word added to the last so making a larger and larger sentence to match user input and looks up each variant as usual and as a like lookup. All happing in one DB query.

3.0.3 / 1.23-SNAPSHOT1  : Added logs to live chat, Added Artificial Inteligence (AI), so that the bot who auto joins the user can answer queries that are then mapped on your application. Added View Live Log requests / logs to the admin menu. (logs view does not appear to pop up/work properly under grails3, maybe its just my test app)


3.0.3 / 1.23  : Release of LiveChat feature for your grails application, yes now your grails can easily incorporate this plugin feature to allow your customers/clients to have a live chat with your staff. You need minor configuration and when someone wants to chat on any page of your site an email is sent to the group of users and or master user to go and join that user in that specific dynamic chat room.

3.0.3 / 1.122-SNAPSHOT1 : Further tidyup of groovy tictactoe files, removal of jackson libraries. 
        Capturing of existing played square and added as modal box alert rather than ending game
        Fixed webcam feature which appears to been broken for a very long time.
        Added endgame and I wish I hadn't started on it, it doesn't do much at the moment.

3.0.3 / 1.22 : Added play again feature to tictactoe, tidyup of some of the existing code for it.

3.0.3 / 1.21 :  Fixed issue with Friends list with new multi room map.
         Added TicTacToe Websocket game as a menu option. Although the modalbox pop up messages 
         does not appear to be working and relates to bootstrap earlier version used which has also
         been added but needs extra work to get it working better.
         Fixed webcam feature which had been broke for a while


3.0.2 :  ported over changes put in for 1.19 on grails2, in short js split, gives more control 
         over loading bootstrap jquery jquery-ui and you can now call via taglib your own style of menus

3.0.1 : Released : Issued with webcam (i think it may be ByteBuffer) - everything else appears to be working