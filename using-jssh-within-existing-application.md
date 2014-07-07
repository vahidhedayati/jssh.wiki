This is how I have ended up calling this plugin within my own application:

A gsp with a selection which lets user choose a tail -f or size of file:
```gsp
<g:form method="post" controller="logWatcher" action="processAction">
<g:select  class="top_form1" name="atype" from="${['tail':'tail -f', 'size':'current size']}" optionKey="key" optionValue="value" />
 		<g:hiddenField name="hostname" value="${server?.name}" />
 		<g:hiddenField name="rpath" value="${}" />
 		<g:hiddenField name="spath" value="${}"/>
 		<g:hiddenField name="instance" value="${validInstance }"/>
<g:select  class="top_form1" name="logFile" from="${apps?.logfiles}" optionKey="name"  optionValue="name" />
<input type="submit" class="btn btn-danger" value="DO IT">
</g:form>

```


Now in my controller I define action according to user selection, the action for tail -f is passed to this plugin and the render is actually default template provided by the plugin.......

```groovy
class LogWatcherController {
	def applicationService
	def connectSsh
	def jsshConfig
	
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
			path="${spath}/${instance}/logs"
		}
		if (atype.equals('tail')) {
			tailLog(hostname,path,logFile)
		}else if (atype.equals('size')) {
			logSize(hostname,path,logFile)
		}
	}

	def logSize(String hostname,String path,String logFile)	{
		flash.message=applicationService.logSize(hostname,path,logFile)
		redirect(url: session.referrer ?: '/')
	}
	
	def tailLog(String hostname,String path,String logFile) {
		String userCommand="cd $path;\ntail -f $logFile"
		connectSsh.setHost(hostname)
		connectSsh.setUsercommand(userCommand)
		session.referrer=request.getHeader('referer')
		def asyncProcess = new Thread({	connectSsh.ssh(jsshConfig)  } as Runnable )
		asyncProcess.start()
		def input=connectSsh.output
		render (plugin: 'jssh', template: '/connectSsh/process', model: [input:input,hostname:hostname,userCommand:userCommand])
	}

}

```