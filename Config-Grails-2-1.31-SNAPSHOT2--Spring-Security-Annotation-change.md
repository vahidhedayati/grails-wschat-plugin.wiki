In order to get spring security annotation to work on your app you will need to do the following on a grails 2 running version 1.31-SNAPSHOT2+

`grails.plugin.springsecurity.controllerAnnotations.staticRules=[`
    `"/wsChatAdmin/**": ["ROLE_ADMIN"],`
     `"/wsChat/authIndex/**": ["ROLE_USER","ROLE_ADMIN"],`
     `"/wsChat/authChat/**": ["ROLE_USER","ROLE_ADMIN"],`
     `"/wsChat/authLiveChatRooms/**": ["ROLE_ADMIN"],`
     `"/wsChat/authViewUsers/**": ["ROLE_ADMIN"],`
     `"/wsChat/authAddBooking/**": ["ROLE_ADMIN"],`
     `"/wsChat/authJoinLiveChat/**": ["ROLE_ADMIN"],`
     `"/wsChat/authLiveChat/**": ["ROLE_ADMIN"],`
     `"/wsChat/authViewLiveChat/**": ["ROLE_ADMIN"],`
    `"/login/auth": ["permitAll"],`
`//    "/**": ["permitAll"]`
`]`


