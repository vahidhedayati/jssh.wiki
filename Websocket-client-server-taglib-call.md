```
<jssh:conn 
username="USERID"
password=""
hostname="HOSTNAME" 
userCommand="tail -f /var/log/tomcat/tc1/catalina.out"
divId="abc213"
hideWhatsRunning="NO"
hideDiscoButton="NO"
hidePauseControl="NO"
hideConsoleMenu="NO"
hideSendBlock="NO"
/>
```


If a preset value is your command you may need to do this:
```
userCommand="${script1.encodeAsJavaScript()}"
```


The only variation is really jssh:conn

This calls an entirely new method of socket connections where there is a master socket connection that does the SSH connection and passes SSH results back to the other Websocket connection being your webpage.

When you send a command, this sends the message from front-end connection to back-end - the backend passes it to SSH which executes your command and passes results through websockets back to your front-end being your webpage.

Its rather complicated to get your head around and is still in progress as in new features.

It will not have as many buttons as the older method since it works in a totally different way

