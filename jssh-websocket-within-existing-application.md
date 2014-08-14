This is very much related to previous wiki page which explained how to get this plugin working within an existing application using the previous ajax polling method.

To the same with sockets this is something you could attempt:

Now includes new config as of 0.8+ (in top tailLog)

Controller action:
```groovy

	def tailLog(String hostname,String path,String logFile) {
		String userCommand="tail -f ${path}/${logFile}"
		String divId=params.divId ?: 'Basic'
		def wshostname=grailsApplication.config.jssh.wshostname ?: 'localhost:8080'
		def hideConsoleMenu='NO'
		def hideSendBlock='YES'
		def hideSessionCtrl='YES'
		def hideWhatsRunning=grailsApplication.config.jssh.hideWhatsRunning ?: 'NO'
		def hideDiscoButton=grailsApplication.config.jssh.hideDiscoButton ?: 'NO'
		def hidePauseControl=grailsApplication.config.jssh.hidePauseControl ?: 'NO'
		//def hideWhatsRunning=grailsApplication.config.jssh.hideWhatsRunning
		//def hideDiscoButton=grailsApplication.config.jssh.hideDiscoButton
		//def hidePauseControl=grailsApplication.config.jssh.hidePauseControl
		//def hideSessionCtrl=grailsApplication.config.jssh.hideSessionCtrl
		def hideNewShellButton=grailsApplication.config.jssh.hideNewShellButton
		render (view: 'tailLog' , model: [hideNewShellButton:hideNewShellButton,hideWhatsRunning:hideWhatsRunning,hideDiscoButton:hideDiscoButton,hidePauseControl:hidePauseControl,hideSessionCtrl:hideSessionCtrl,hideConsoleMenu:hideConsoleMenu,hideSendBlock:hideSendBlock,divId:divId, hostname:hostname,userCommand:userCommand,wshostname:wshostname])
	}
	
```


now a gsp for this action 
```gsp
<!DOCTYPE html>
<html>
	<head>
		<meta name="layout" content="main">
	    <link rel="stylesheet" href="${resource(dir: 'css', file: 'jssh.css')}" type="text/css">
		<g:set var="entityName" value="${message(code: 'TailLogs.label', default: 'Tail Logs')}" />
		<title><g:message code="default.list.label" args="[entityName]" /></title>
	</head>
	<body>
		<g:render plugin="jssh" template="/connectSsh/socketprocess" model="${[hideNewShellButton:hideNewShellButton,hideWhatsRunning:hideWhatsRunning,hideDiscoButton:hideDiscoButton,hidePauseControl:hidePauseControl,hideSessionCtrl:hideSessionCtrl,hideConsoleMenu:hideConsoleMenu,hideSendBlock:hideSendBlock,divId:divId,  username:null,port:null,password:null,hostname:hostname,userCommand:userCommand,wshostname:wshostname]}"/>				
	</body>
</html>

```

That is it you should find the tailLog action triggers plugin socketprocess template within your gsp and carries out the command as sent.

In this version there are no username/password etc sent since the authentication information is held in main application Config.groovy as per definition of the configuration of the plugin