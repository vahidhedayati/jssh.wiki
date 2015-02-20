```
import grails.plugin.jssh.JsshPermissions
import grails.plugin.jssh.JsshUser
import grails.plugin.jssh.logging.ConnectionLogger

class BootStrap {

    def init = { servletContext ->
		
		addAdmin('fred', 'admin')
		addAdmin('joe', 'admin')
		
    }
    def destroy = {
    }
	
	private void addAdmin(String username,String group) {
		JsshUser user
		JsshPermissions perm = JsshPermissions.findOrSaveWhere(name: group).save(flush:true)
		user = JsshUser.findByUsername(username)
		if (!user) {
			ConnectionLogger addlog = addLog()
			user = new JsshUser(username:username, permissions: perm, conlog: addlog, servers: [], groups: [])
			if (!user.save(flush:true)) {
				log.info "Error saving record"
			}
		}
	}
	private ConnectionLogger addLog() {
		ConnectionLogger.withTransaction {
			ConnectionLogger logInstance = new ConnectionLogger(connections: [], commands: [])
			if (!logInstance.save(flush:true)) {
				log.info "Error saving record addLog()"
			}
			return logInstance
		}
	}
}
```