# servers
 ~/SERVERS/

***

# deploy in tomcat ver 8.0.27

Config: 
1. No configuration needed.

Test: 
1. works!
2. Tested for files up-to 6GB 

*** 
# deploy in wildfly:8.2.1.Final

1. dir -> ~/SERVERS/wildfly-8.2.1.Final 
2. change ports -> standalone.xml -> 18080 for application, 19990 for admin
```
<socket-binding name="management-http" interface="management" port="${jboss.management.http.port:19990}"/>
<socket-binding name="management-https" interface="management" port="${jboss.management.https.port:19993}"/>
<socket-binding name="ajp" port="${jboss.ajp.port:8009}"/>
<socket-binding name="http" port="${jboss.http.port:18080}"/>
```
3. start -> $dir/bin/standalone.sh
4. http://localhost:18080/ 
5. artifact in -> ~/repos/xx/RestFileUploader/target 