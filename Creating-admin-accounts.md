
##### Creating admin accounts, in your bootstrap.groovy add something like this:

```groovy
import grails.plugin.wschat.ChatPermissions
import grails.plugin.wschat.ChatUser
import grails.plugin.wschat.ChatUserProfile

class BootStrap {
    def init = { servletContext ->		

                //Add admin group
		def perm=ChatPermissions.findOrSaveWhere(name: 'admin').save(flush:true)

                //Add user firefox and bind to admin group set ChatUser object to be called ff
		def ff=ChatUser.findOrSaveWhere(username:'firefox', permissions:perm).save(flush:true)

                //Add user chrome and bind to admin group set ChatUser object to be called c
		def c=ChatUser.findOrSaveWhere(username:'chrome', permissions:perm).save(flush:true)
                
                /*
                 * First 3 are sufficient but if you are testing features such as liveChat
                 * or room Bookings then ensure you add the users email address to their profile
                 * this will then mean the plugin will pick them up to be emailed when emails are
                 * triggered under liveChat or Chat room Bookings
                */

                //Add users profile information and set email address for ChatUser object c(Chrome)
                ChatUserProfile.findOrSaveWhere(chatuser:c, email:'actualEmail@gmail.com').save(flush:true)

                //Add users profile information and set email address for ChatUser object ff(firefox)
                ChatUserProfile.findOrSaveWhere(chatuser:ff, email:'actualEmail@firefox.com').save(flush:true)


    }
    def destroy = {
    }
}

```