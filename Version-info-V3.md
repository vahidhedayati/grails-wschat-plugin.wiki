Version Information for grails 3:

```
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