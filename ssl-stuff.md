```bash
$ rm .keystore*
$ gv 3
$ $JAVA_HOME/bin/keytool -genkey -alias tomcat -keyalg RSA
Enter keystore password:  
Re-enter new password: 
What is your first and last name?
  [Unknown]:  
What is the name of your organizational unit?
  [Unknown]:  
What is the name of your organization?
  [Unknown]:  
What is the name of your City or Locality?
  [Unknown]:  
What is the name of your State or Province?
  [Unknown]:  
What is the two-letter country code for this unit?
  [Unknown]:  
Is CN=Unknown, OU=Unknown, O=Unknown, L=Unknown, ST=Unknown, C=Unknown correct?
  [no]:  yes

Enter key password for <tomcat>
	(RETURN if same as keystore password):  
Re-enter new password: 
$ 
$ 
$ $JAVA_HOME/bin/keytool -genkey -alias tomcat -keyalg RSA
Enter keystore password:  
keytool error: java.lang.Exception: Key pair not generated, alias <tomcat> already exists
$ keytool -delete -alias tomcat
Enter keystore password:  
$ $JAVA_HOME/bin/keytool -genkey -alias tomcat -keyalg RSA
Enter keystore password:  
What is your first and last name?
  [Unknown]:  
What is the name of your organizational unit?
  [Unknown]:  
What is the name of your organization?
  [Unknown]:  
What is the name of your City or Locality?
  [Unknown]:  
What is the name of your State or Province?
  [Unknown]:  
What is the two-letter country code for this unit?
  [Unknown]:  
Is CN=Unknown, OU=Unknown, O=Unknown, L=Unknown, ST=Unknown, C=Unknown correct?
  [no]:  yes

Enter key password for <tomcat>
	(RETURN if same as keystore password):  
Re-enter new password: 




$JAVA_HOME/bin/keytool -list -keystore ~/.keystore 
Enter keystore password:  

Keystore type: JKS
Keystore provider: SUN

Your keystore contains 1 entry

tomcat, 16-Feb-2016, PrivateKeyEntry, 
Certificate fingerprint (SHA1): DE:C5:C2:FD:F8:24:04:92:9E:3C:D4:CE:1E:7F:6A:33:EC:52:B2:1F


keytool -list -keystore "$JAVA_HOME/jre/lib/security/cacerts"





/IdeaProjects/test$ sudo keytool -import -noprompt -trustcacerts -alias tomcat  -file /home/userDocuments/localhost.csr -keystore "$JAVA_HOME/jre/lib/security/cacerts" -storepass changeit
Certificate was added to keystore



grails -Dserver.port=8081 -Djavax.net.ssl.trustStore="$JAVA_HOME/jre/lib/security/cacerts"-Djavax.net.ssl.trustStorePassword=changeit run-app -https

```