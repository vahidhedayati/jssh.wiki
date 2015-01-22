Enabling backend ping-pong to front-end - to keep connection alive

```
<jssh:socketconnect 
hostname="localhost" 
username="MYUSER" 
port="22"
password="PASS" 
userCommand="tail -f /tmp/test.log"
enablePong="true"
pingRate="50000"
divId="logs2"
/>
<div id="logs2"></div>
```

Above will send a blank message every 50 second  polling.

How it works is that when you enablePong and set a pingRate what ever millisecond value you set at that point the websocket connection sends a ping message to your webpage. When your webpage sees a message of ping it sends back a pong straightaway. The Websocket Server receives this and waits for the set time before sending Ping. Rinse + Repeat until the connection is closed or browser shut down.

