
For the new websocket multi method connection call - which is within the admin cog,  you will need to use keys. You need to keep the actual keys per account on an accessible file system to the webserver serving your app, key files require read access for your tomcat user in order to make SSH connections.

This is really a solution for those lets say that have generic system accounts in place. So admin that can do pretty much everything. Webuser that can do things within the scope of apache and so on. With that in place and the keys available to your site you can then let end users log in with their real ids. Use the shared ids which is all then mapped within the plugin. Each webuser can be configured to use lets say admin account in a different way with different blacklists/rewrites.

This command once you have keys would need to be done per host that needs key access, most people would use puppet or similar to push out the generic keys to all hosts.

```
ssh-copy-id -i $HOME/.ssh/id_rsa.pub $user@$remote_home
```
