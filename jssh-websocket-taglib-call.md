This is an example of a rewrite of plugin method to do exactly what I want it to do, in this case. It shows the same sort of form page (customizable). Upon submit grails checks to see if username and password was provided.. If so it will call the tag lib to process the request.

So in effect this now requires the end user to actually authenticate with their details and will not fall back to the default key file which equates to automation login. So in short this way we ensure the user is the real user attempting to open a shell via the web interface to a given Linux hostname.

Suggestion would be to use https urls for these sort of calls... since username/password is being transmitted. 

custom ssh call
```groovy
def ssh() { 
		
	}
```


For assets based sites replace the link rel link below to, you may to have also pull it in local css folder...
```
<asset:stylesheet href="jssh.css" />
```

ssh view file ssh.gsp:
```gsp
<link rel="stylesheet" href="${resource(dir: 'css', file: 'jssh.css')}" type="text/css">
		<g:set var="entityName" value="${message(code: 'SSH.label', default: 'SSH Controller')}" />
		<title><g:message code="default.list.label" args="[entityName]" /></title>
	</head>

<body>
	
<div class="container">


<div class="btn btn-block"><h5>SSH Connect</h5></div>

	<div  class="form-group form-condensed">
	
	<g:form method="post"  action="procsock" >

			<div class="authList" id="authList">	
			<div class="row">
				<div class="col-sm-4">
				<div class="form-group">
	 				<label for="username">SSH Username:</label>
					<g:textField name="username"  placeholder="Username?" class="form-control form-fixer"/>
				</div>
				</div>
		
				<div class="col-sm-4">
				<div class="form-group">
					<label for="password">SSH Password:</label>
	 				<g:passwordField name="password"  placeholder="password?" class="form-control form-fixer"/>
				</div>
				</div>
		
				<div class="col-sm-4">
				<div class="form-group">
					<label for="hostname">SSH Hostname:</label>
					<g:textField name="hostname" placeholder="hostname?" class="form-control form-fixer"/>
				</div>
				</div>
			</div></div>
		
		
		<div class="row">
			<div class="col-sm-12">
    		<div class="form-group">
				<label for="execcommand">Execute Command:</label>
				<textarea name="userCommand" id="console" placeholder="Line separated commands to execute"></textarea>
			</div>
			</div>
		</div>	
	
		<div class="row">
			<div class="col-sm-12">
	
				<g:submitButton  class="btn btn-primary" name="ssh" value="SSH" />
			</div>
		</div>	
	</g:form>
```
Controller custom socketprocess call:

```groovy	
	def procsock() {

		
		String username=params.username
		String password=params.password
		String hostname=params.hostname
		String userCommand=params.userCommand
	  String divId=params.divId ?: 'Basic'
		def wshostname=grailsApplication.config.jssh.wshostname ?: 'localhost:8080'
		def hideConsoleMenu=grailsApplication.config.jssh.hideConsoleMenu
		//def hideSendBlock=grailsApplication.config.jssh.hideSendBlock
		def hideSendBlock="NO"
		def hideWhatsRunning=grailsApplication.config.jssh.hideWhatsRunning
		def hideDiscoButton=grailsApplication.config.jssh.hideDiscoButton
		def hidePauseControl=grailsApplication.config.jssh.hidePauseControl
		def hideSessionCtrl=grailsApplication.config.jssh.hideSessionCtrl
		//def hideNewShellButton=grailsApplication.config.jssh.hideNewShellButton
		
		def hideNewShellButton="NO"
		
		[hideNewShellButton:hideNewShellButton,hideWhatsRunning:hideWhatsRunning,hideDiscoButton:hideDiscoButton, hidePauseControl:hidePauseControl, hideSessionCtrl:hideSessionCtrl, hideConsoleMenu:hideConsoleMenu,hideSendBlock:hideSendBlock,divId:divId, hostname:hostname,userCommand:userCommand,wshostname:wshostname,username:username,password:password]
		
	}
```


custom socketprocess.gsp - that calls the taglib from within plugin

```gsp

<g:if test="${username && password }">
<jssh:socketconnect 
username="${username }"
password="${password }"
hostname="${hostname}" 
userCommand="${userCommand}"
divId="${divId}"
hideWhatsRunning="${hideWhatsRunning }"
hideDiscoButton="${hideDiscoButton }"
hidePauseControl="${hidePauseControl }"
hideSessionCtrl="${hideSessionCtrl }"
hideConsoleMenu="${hideConsoleMenu}"
hideSendBlock="${hideSendBlock}"
hideNewShellButton="${hideNewShellButton}"

/>
</g:if>
<g:else>
Must provide username/password to use this feature - 
</g:else>
```