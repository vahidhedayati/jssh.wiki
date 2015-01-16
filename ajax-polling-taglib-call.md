```gsp
<jssh:ajaxconnect hostname="localhost" username="myuser" 
template="/optional/file"
port="{optional : your ssh port}"
password="mypass" 
userCommand="sudo tail -f /var/log/syslog"
/>
```

 
Remember if you have defined usernames,passwords,keys etc in your config.groovy then there is no need to define those values in any of the calls above..


### divId="logs2"
To call websocket connections multiple times on page, you need to set divId within taglib call as above.. this then means you could tail logs from multiple servers using the socketconnect taglib call.
