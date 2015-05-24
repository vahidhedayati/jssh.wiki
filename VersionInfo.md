```

1.10 - Moved to concurrentHashMaps. centralised connection service. ensured all socket methods properly disconnect from backend. I think new issues with concurrency now exists if user closes window. Made it ready for grails 3.

1.9 - After watching grails transactions on gr8-eu by Burt I picked up on some of my mistakes and hopefully fixed how this plugin works so far as keeping a cleaner/faster application.  All services that are non transactional cleaned up. All that are in between have @Transaction defined per call. Added EDIT options to servers/groups/users. This now means on jsshUser if you first goto the group and remove the groups(s), you should then be able to remove the jsshUser - which had not been possible pre - 1.9


1.8 - SNAPSHOT - missed out a tiny but major issue / fix to backend client looking for frontend - so if frontend webpage is closed the backend attempts to look for frontend for a while if not found it will drop entire connection - relieving backend ssh actual connection.

1.8 - Removed the additional endpoint (introduced in 1.7 a backward step rushed in to allow jssh:socketconnect to work when called multiple times on 1 gsp page. This was fixed by moving ssh configuration information to websocket session.

1.7-SNAPSHOT:  - Left println in a few places whilst testing - removed 

1.7:  A variety of issues spotted whilst running in prod. When a user left page using jssh:conn the plugin logged frontend no longer available but kept repeating and keeping connection open. disconnect now sent to backend.

     Using older jssh:socketconnect method under 1.6 and whilst attempting to connect to mutiple ssh connections on one page caused the connections to repeat one of the questions on that page and hence the output was a repeat of one out of how ever many connections. - Rolled back previous end point and in some ways now removes complication of one end point trying to carry out different methodologies of socket connections.

1.6: completion of domainClass concepts - this works with jssh:conn <jssh:loadAdmin  added

1.5: completed admin interface + new connectUser taglib all added, cloning profile features added

1.4: admin interface completed, slick edit/update features added

1.3:     tidy up additional work around ui introduced in 1.2 and new functionality to blacklist 
         certain commands as well as command rewrites i.e. aliases so shutdown becomes uptime. 
         (per sshuser of each webuser, meaning webuser_a may get different black list for sshuser 
         admin when compared to webuser_b).

1.2:     Issues with connections left open with jssh:conn call in 1.0/1.1 fixed.
         Ping/Pong fixed and should now work with multi calls.
         Commands to hosts not connected fixed to not return stack trace.

1.1:           Renamed Services to all start with Jssh to stop any conflicts with enduser App or 
               my other plugins with similar naming convention..
               added realUser as a taglib value so in case of multi call - the realUser would be used to 
               store logs/connections under real username

1.0:           Release of version 1 included working multi ssh connections via new <jssh:conn call
               Allowing broadcast of SSH commands to a group of servers.

0.29-SNAPSHOT: This was a quick release to push out major changes inline/ready for release 1.
               Included a variety of new domainClasses to log/store ssh connections/commands
               New working client/server Websocket connections
 
0.29 :     Entire new ssh connection method involving Client/Server websocket connection model.
           Dumb front end websocket connection that just received messages. Backend Websocket does
           the SSH connection and sends executable commands from frontend directly to ssh and sends 
           results back to frontend.

           Ping/pong process changes on older websocket method - to send a ping from ssh connection 
           to webpage and webpage sockets then responds with pong. There is a delay according to what
           you set with repeat of this so long as session is left open. 
 
0.28-SNAPSHOT3 :     Simply put as a bad day - forgot to add usersession to one of the update functions

0.28-SNAPSHOT2 :    Had stripped off important \n from usercommand - initial command was not being 
                    triggered. further lockdown around pingpong.

0.28-SNAPSHOT1 :    Added bash color parsing functionality - since html is converted to actual html 
		    - elements stripped for now. Moved pingPong out of process to each async block -
                    trying to stop errors produced. since adding new feature
			Added jssh.security="enabled" 
                     as a Config.groovy option which then adds hardening around new sessions 
		     + front end buttons functions if allowed or not
 
0.28 :	        Enabled backend pingpong, this will come in handy if you have a special network
	 	circumstances where by you are using this plugin for example to tail -f a log 
	 	file and if after a set time nothing is returned from backend - up till this 
	 	release on my current work network connections were dropped.
	 	Either enable the following options in your Config.groovy or call it when 
	 	required when calling the socketconnect taglib
	 	
	 	enablePong="true"  //enable pingpong
		pingRate="1"   //ever minute
		pingInterval="50000" //sleep and try looking every 50 seconds
		pingMessage=""  //do you really want to send a pong message?


0.27-SNAPSHOT2 	:	Custom pingpong added to plugin , allowing you to define pingpong period / message.

0.27-SNAPSHOT1	: 	Observation of log lines longer than screen caused previous release to extend line further than visible.
					code block re-added - appears to fix issue, scrolltobottom now working with code block.

 0.27-SNAPSHOT 	: 	Codeblock causing issues with scrolling, removed. Tidy up of config calls.
 					added addAppName as another overridable configuration option
 					
 
 0.27 	: 	Added Javascript to escapeHtml within socket/ajaxpoll pages. 
 			Response returned from backend if html was not displayed correctly.
 
 0.26 	:	Updated Environment development in JsshEndPoint, bug spotted on grails-wschat-plugin
 
 0.25-SNAPSHOT : Removed userCommand var within javascript - testing - appears to conflict on multi calls of taglib
 
 0.25	: 	Tidy up of DataSource, config options returning object. 
 		  	Additional documentation around end scripts added to README.
 		  	HideNewShellButton config was not being passed through. 		
  	
 0.24	: 	Tidy up of Config calls 
 
 0.23 	: 	Untested in prod - another plugin wschat revised/fixed - 
 			rolled over to this plugin
 
 0.22	:	Tidy up - removal of Holders.config, removed _Events.groovy listener 
 			added to plugin descriptor.
 
 0.21 	: 	Last attempt a stab in the dark due to actual app ver compatibility issues.
 			Issue now fixed. Another problem with ajax poll method where outputReset 
 			generated a 404 in debug - fixed.
 			
 0.20	:	Javascript added to parse through textarea and send line by line to socket
 	 		connection.
 			It worked so long as textarea contained 1 command, caused socket errors
 			otherwise.
 			Now should support multiple commands seperated by line breaks within
 			textarea.
 			This should also fix taglib issue http://stackoverflow.com/questions/25852017/grails-taglib-retain-new-line-breaks-from-controller
 			
 0.19 	: 	Timeout defined for end point, pluginbuddy updated.
 
 0.18	:	Moved over to 2.4.2. Tidy up of grails app version called in pluginbuddy
 
 0.17	: 	Issues with SendBlock custom calls not working again another security check 
 			need to revisit

 0.16	: 	Problem related to lockdown if hideSesionCtrl was set to no in config the 
 			check conflicted with custom calls + terminal access.
			Will revisit logic later

 0.15	: 	ssh.disconnect removed from initial command  / unexpected behaviour for 
 			terminal view
	
 0.14 	: 	Tests against 2.4 failed - plugin reviewed fixed for apps 2.4+ - remoteForm 
 			call now working under 2.4 with 0.14 but not on grails pre 2.4
 
 0.13	:	missing tags for new newShellButton added
 
 0.12 	:	New Shell / Close shell buttons added - like a console reconnect 
 			Connection count now displayed - showing how many current connections there 
 			are to backend
 		
 0.11 	: 	taglib override config calls missed out in 0.9/0.10 added in 0.11
 
 0.10	:	New override configuration added to control all aspects of frontend calls.

 0.9 	:	More UI tidyup - added session.close to all close methods, just incase 
 			there is still a session ongoing.
 			Override Config added to enable/disable frontend same ssh connection or 
 			new ssh connection per command sent via websockets. Look for 
 			hideSessionCtrl="YES" in above Config.groovy. 
 
 0.8 	: 	New configuration added to disable/enable aspects on view
 
 0.7 	:	Minor change - updated BuildConfig websockets-api set export to false - 
 			conflicting with tomcat in production
 
 0.6 	: 	UI Updates + fixed channel re-use issues for dynamic calling backend ssh 
 			connection 
 			Fixes for remoteForm calls - still not working, left alone for now.
 			Returns missing some calls to the r:layoutResources tag (due to complexity 
 			to cater for assets/resources)
 			On a normal site with assets/resources defined - should be fairly easy to 
 			fix (local calls).
 		
 		
 0.5 	: 	Websockets added to j2ssh - and we are rocking !
 			Websockets remoteForm method added, which can be used as an example 
 			for having multiple calls on the same page using front end forms. 
 			Check out taglibs for direct calls from within gsps.
  			Old ajax calls left alone.
  		
 0.4 	:	content passed from j2ssh to view is now changed to return appended value 
 			rather than entire replacement
 			of content. As a result a few things changed, buffer sizing removed from 
 			_process.gsp - 
 			content is now ongoing rolling content from back end appended to HTML view.
 			SSH port configuration enabled
 		
 0.3 	: 	Unlimited BufferSize added by setting value as 0, _process template 
 			override 
 			feature provided.
 			by either posting a form which has new template value or in TAGlib adding 
 			template="/path/to/my/template"
 			BufferSize connection input type added to process page on mouseOut will set 
 			the value as what user defines 
 			on process page
 
 0.2 	:	added auto scrolling to terminal window, fixed close connection to work 
 			regardless of connection or not. Added friendly messages for bad login, 
 			host connection issues. Added bootstrap CSS + buttons.
 			BUFFFERSIZE added as a configuration option to ease on browser slowing down.
```
