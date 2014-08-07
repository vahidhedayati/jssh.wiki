
Controller custom socketprocess call:

```groovy	
	def socketprocess(String command,String hostname,String username,String password) {
        String divId=params.divId ?: 'Basic'
        def wshostname=grailsApplication.config.jssh.wshostname ?: 'localhost:8080'
        def hideConsoleMenu=grailsApplication.config.jssh.hideConsoleMenu
        def hideSendBlock=grailsApplication.config.jssh.hideSendBlock	
		def hideWhatsRunning=grailsApplication.config.jssh.hideWhatsRunning
		def hideDiscoButton=grailsApplication.config.jssh.hideDiscoButton
		def hidePauseControl=grailsApplication.config.jssh.hidePauseControl
		def hideSessionCtrl=grailsApplication.config.jssh.hideSessionCtrl
		def hideNewShellButton=grailsApplication.config.jssh.hideNewShellButton
        render (view: 'socketprocess' , model: [hideNewShellButton:hideNewShellButton,hideWhatsRunning:hideWhatsRunning,hideDiscoButton:hideDiscoButton, hidePauseControl:hidePauseControl, hideSessionCtrl:hideSessionCtrl, hideConsoleMenu:hideConsoleMenu,hideSendBlock:hideSendBlock,divId:divId, hostname:hostname,userCommand:command,wshostname:wshostname,username:username,password:password])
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