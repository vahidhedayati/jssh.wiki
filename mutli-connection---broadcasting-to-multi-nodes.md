Terminator for the browser :)

broadcast provides an input box that when commands are put in will send to all given SSH connections below it. They will process and update the screen. So in effect group broadcast ssh servers via your grails app....


```gsp
<jssh:broadcast 
jsshUser="myrealId3"
jobName="multiConnect" 
divId="logs1"
/>
----------
<jssh:conn hostname="localhost"
jsshUser="realuser_randid1"
jobName="multiConnect" 
username="mx1" 
port="22"
password="" 
userCommand="uname -a"
adminTemplate=""
divId="logs2"
/>


<jssh:conn hostname="192.168.1.4"
jsshUser="realuser_randid2"
jobName="multiConnect" 
username="vahid" 
port="22"
password="" 
userCommand="uname -a"
adminTemplate=""
divId="logs3"
/>


```