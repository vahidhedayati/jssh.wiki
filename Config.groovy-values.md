
Configure SSH and SCP by adding properties to grails-app/conf/Config.groovy under the "jssh" key:

```groovy
/*
* Option set a global username to access ssh through to remote host
* If you are going to define user from above commands then 
* leave it with empty speech marks
*/
jssh.USER = "USER"


/*
* The password leave blank if you are about to use SSH Keys, 
* otherwise provide password to ssh auth
*/
jssh.PASS=""


/* 
* The ssh key is your id_rsa or id_dsa - please note your 
* tomcat will need access/permissions to file/location
*/
jssh.KEY="/home/youruser/.ssh/id_rsa"


/*
* If you use a key pass for your key connections then provide it below
*
/
jssh.KEYPASS=""


/*
*The ssh port to connect through if not given will default to 22
*/
jssh.PORT="22"


/*
* This is the most important configuration required for websocket calls
* in my current version the hostname is being defined by tomcat start up setenv.sh
* In my tomcat setenv.sh I have
* HOSTNAME=$(hostname)
* JAVA_OPTS="$JAVA_OPTS -DSERVERURL=$HOSTNAME"
*
* Now as per below the hostname is getting set to this value
* if not defined wschat will default it localhost:8080
*
*/
jssh.wshostname=System.getProperty('SERVERURL')+":8080"



/*
* jssh EndPoint timeout
* by default if not defined this is set to 0
* 0 = do not disconnect on idle activity
* value can be set in milliseconds
*/
jssh.timeout="800200"


/* disable.login
* Typically you should have some form of authentication mechanism 
* from which you would lock down the default index pages that allows interaction
* If you do not set this to YES 
* This will then disable the default index pages that allows interaction. 
*/
jssh.disable.login="NO"


/*--------------------------------------------------------------------------*/
/* WEB PAGE SPECIFIC CONFIGURATION */

/*
* NEWCONNPERTRANS
* Stands for NEW CONNnection PER TRANSaction
* watch the video to understand how / what this is doing..
*/ 
jssh.NEWCONNPERTRANS='NO'


/* hideSessionCtrl
* this controls two buttons giving end user feature to enable new sessions per transaction or not
* set this to YES if you wish the users to see the buttons + control action via front end.
* This must be set to YES if you wish to not let end user override above defined value
*/
jssh.hideSessionCtrl="NO"


/* hideAuthBlock 
* if set to YES will Hide Authentication/server block
* on the main page that loads up form to submit to remote host
* If you have configured 
*/
jssh.hideAuthBlock='NO'


/* hideConsoleMenu
* Has got a little more complex from 0.10.
* If disabled it will attempt to hide all controls such as pause/resume/disconnect
* If disabled it will also check for :  
* hidePauseControl + hideDiscoButton
* if those two are set to no then it will show those two buttons
*/
jssh.hideConsoleMenu="NO"


/* hideSendBlock
* this will come in handy if you wish to hide away remote execution block from end user
* set this to YES if you no longer wish end users to be able to execute remote commands
*/
jssh.hideSendBlock="NO"


/* hidePauseControl
* This hides the control buttons to pause/resume logs
*/
jssh.hidePauseControl="NO"


/* hideWhatsRunning
* This hides the label that shows what host the user is connected to and what command is being executed
*/
jssh.hideWhatsRunning="NO"


/* hideDiscoButton
* This hides the disconnect button
* unsure why you would want to - but maybe you do
*/
jssh.hideDiscoButton="NO"



/* hideNewShellButton
* This hides two buttons new shell / close shell
* as of 0.12  new shell was introduced
* its off of NSPT from earlier versions
* a cleaner way of controlling new shells/closing shells. 
*/

jssh.hideNewShellButton="NO"


/* Customised ping-pong variables
* Even though websocket timeout is set to not time out
* within current network it appears to drop tail -f connections 
* using the following options backend will attempt to keep connection going by sending
* messages per defined interval to frontend user. 
*/
//Boolean to enable backend poll
jssh.enablePong=true
// In minutes
jssh.pingRate=2

// In seconds (sleep time) 
jssh.pingInterval=5000

//message to send as pong - can be '' (nothing)
jssh.pingMessage="pingpong"


/* Security - by default off
* if enabled and you have disabled new channels / sessions
* end user can not attempt to override these
*/
jssh.security="enabled"

```	


So besides the configuration items such as username/keys etc for the actual view, I have enabled the following options:

```groovy
jssh.disable.login="YES"
jssh.NEWCONNPERTRANS='NO'
jssh.hideSessionCtrl="YES"
jssh.hideAuthBlock='NO'
jssh.hideConsoleMenu="YES"
jssh.hideSendBlock="YES"
jssh.hidePauseControl="NO"
jssh.hideWhatsRunning="NO"
jssh.hideDiscoButton="NO"
jssh.hideNewShellButton="YES"

// Enable this to see ping messages going through
jssh.debug="on"



```

The above now means there are no pages that end users can interact with so far as default plugin goes, when the actual site sends something via this plugin, the view (being socketprocess) disables everything besides pause/resume logs and disconnect.

You can tweak the above to meet your criteria...

