```gsp

<!-- New websockets connector tag lib -->
<jssh:socketconnect hostname="localhost" username="myuser" 
template="/optional/file"
port="{optional : your ssh port}"
password="mypass" 
userCommand="sudo tail -f /var/log/syslog"
divId="logs2"
/>
```

Complete call allowing you to customise all override values per call or if not defined according to your config.groovy values:
```gsp
<jssh:socketconnect hostname="localhost" username="myuser" 
template="/optional/file"
port="{optional : your ssh port}"
password="mypass" 
userCommand="sudo tail -f /var/log/syslog"
divId="logs2"

wshostname="new_WEBSOCKET_HOSTNAME"
hideWhatsRunning="NO"
hideDiscoButton="NO"
hidePauseControl="NO"
/>
```