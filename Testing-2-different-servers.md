# jax-rs examples

0. https://docs.wildfly.org/16/Developer_Guide.html#JAX-RS_Reference_Guide
1. https://github.com/javaee-samples/javaee7-samples/tree/master/jaxrs
2. https://docs.jboss.org/author/display/WFLY10/Java+API+for+RESTful+Web+Services+%28JAX-RS%29

# servers
 ~/SERVERS/

***

# deploy in tomcat ver 8.0.27

Config: 
1. No configuration needed.

Test: 
1. **works!**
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
5. artifact in -> ~/repos/xx/RestFileUploader/target/BioUploadv03.war

```
Deployment failed: BioUploadv03.war: 
{ "outcome" : "failed", "failure-description" : 
{"JBAS014671: Failed services" : {"jboss.undertow.deployment.default-server.default-host./BioUploadv03" :
 "org.jboss.msc.service.StartException in service jboss.undertow.deployment.default-server.default-host./BioUploadv03: 
Failed to start service\n Caused by: com.sun.jersey.api.container.ContainerException: 
The ResourceConfig instance does not contain any root resource classes."}}, "rolled-back" : true }
```

*** 
# deploy in wildfly:10.1.0.Final

```
Deployment failed: BioUploadv03.war: 
{ "outcome" : "failed", "failure-description" : 
{ "WFLYCTL0080: Failed services" : 
{"jboss.undertow.deployment.default-server.default-host./BioUploadv03" : "org.jboss.msc.service.StartException in service jboss.undertow.deployment.default-server.default-host./BioUploadv03: 
com.sun.jersey.api.container.ContainerException: 
The ResourceConfig instance does not contain any root resource classes.\n Caused by: com.sun.jersey.api.container.ContainerException: 
The ResourceConfig instance does not contain any root resource classes."},
 "WFLYCTL0412: Required services that are not installed:" : ["jboss.undertow.deployment.default-server.default-host./BioUploadv03"], "WFLYCTL0180: Services with missing/unavailable dependencies" : null }, "rolled-back" : true }

```

## fix
how to disable jax-rs ?  <p>

## uploading 3GB

```
Caused by: java.io.IOException: UT000020: Connection terminated as request was larger than 10485760
	at io.undertow.conduits.FixedLengthStreamSourceConduit.checkMaxSize(FixedLengthStreamSourceConduit.java:168)
	at io.undertow.conduits.FixedLengthStreamSourceConduit.read(FixedLengthStreamSourceConduit.java:229)
	at org.xnio.conduits.ConduitStreamSourceChannel.read(ConduitStreamSourceChannel.java:127)
```

test 4.2GB
```
/subsystem=undertow/server=default-server/http-listener=default/:write-attribute(name=max-post-size,value=4200000000)
```

```
result should be:

{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}
```

**Works for a 3GB file, should be sufficient for now.**

