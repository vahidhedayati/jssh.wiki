```groovy

class LogWatcherController extends JsshConfService {
	
	//def applicationService
	//def connectSsh
	//def jsshConfig
	def jsshRandService


def processAction() {
		String hostname=params.hostname
		String rpath=params.rpath
		String logFile=params.logFile
		String spath=params.spath
		String instance=params.instance
		String atype=params.atype

		String path=rpath
		session.referrer=request.getHeader('referer')
		if (!rpath) {
			if (spath) {
				path="${spath}/${instance}/logs"
			}
		}
		if ((!logFile)||(!path)) {
			flash.message="Could not proceed with action, either no log file selected or something else has gone wrong"
			redirect(url: session.referrer ?: '/')
			return
		}
		if (atype.equals('tail')) {
			tailLog(hostname,path,logFile)
			return
		}else if (atype.equals('size')) {
			logSize(hostname,path,logFile)
			return
		}

	}

	def logSize(String hostname,String path,String logFile)	{
		flash.messag = applicationService.logSize(hostname,path,logFile)
		redirect(url: session.referrer ?: '/')
	}

	def tailLog(String hostname,String path,String logFile) {
		String userCommand = "tail -f ${path}/${logFile}"
		String divId = params.divId ?: 'Basic'
		def wshostname = config.wshostname ?: 'localhost:8080'
		def hideConsoleMenu = 'NO'
		def hideSendBlock = 'YES'
		def hideSessionCtrl = 'YES'
		def hideWhatsRunning = config.hideWhatsRunning ?: 'NO'
		def hideDiscoButton = config.hideDiscoButton ?: 'NO'
		def hidePauseControl = config.hidePauseControl ?: 'NO'
		def hideNewShellButton = config.hideNewShellButton
	        String jobName = jsshRandService.shortRand('job')

		boolean frontend = false

		String uri="ws://${wshostname}/${appName}/${APP}/${jobName}"

		Map model = [frontend: frontend, uri:uri, hideNewShellButton:hideNewShellButton, hideWhatsRunning:hideWhatsRunning,
			hideDiscoButton:hideDiscoButton,hidePauseControl:hidePauseControl,hideSessionCtrl:hideSessionCtrl,
			hideConsoleMenu:hideConsoleMenu,hideSendBlock:hideSendBlock,divId:divId, hostname:hostname,
			userCommand:userCommand,wshostname:wshostname]
		
		render (view: 'tailLog' , model: model )
	}


```


GSP tailLog:

```gsp
<!DOCTYPE html>
<html>
<head>
<meta name="layout" content="main">
<g:set var="entityName"
	value="${message(code: 'TailLogs.label', default: 'Tail Logs')}" />
<title><g:message code="default.list.label" args="[entityName]" /></title>
<asset:javascript src="jssh.js" />
<asset:stylesheet src="jssh.css" />
</head>
<body>
	<jssh:socketconnect hostname="${hostname}" userCommand="${userCommand}"
		realUser="${session?.user}" divId="${divId}" enablePong='true'
		pingRate='50000' />
	<div id="${divId}"></div>
</body>
</html>

```

