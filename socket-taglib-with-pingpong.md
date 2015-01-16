Enabling backend ping-pong to front-end - to keep connection alive

```
<jssh:socketconnect 
hostname="localhost" 
username="MYUSER" 
port="22"
password="PASS" 
userCommand="tail -f /tmp/test.log"
enablePong="true"
pingRate="1"
pingInterval="50000"
pingMessage=""
divId="logs2"
/>
<div id="logs2"></div>
```

Above will send a blank message every 1 minute polling every 50 seconds change pingMessage to something else to show it is sending it, if you wish to test this.
