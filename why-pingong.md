
Websockets by default can be configured to have a timeout for connections, setting this to 0 will set websockets to not time out.  This principal works usually in a standard websocket implementation. 

(the following is my own clonclusion)

In this plugin SSH connections/commands are sent via async, this puts the websocket request as a background task that pushes messages to frontend as of and when they come in. I think this is where the layer of async breaks the rule of a typical websocket connection.

The reason pingpong was introduced was to keep the async conection alive by sending an invisible ping/pong between backend/frontend connections.

```gsp
enablePong="true"
pingRate="20000"
```

so add the above to each call and you should find the rate i.e. milliseconds before next ping is sent to client.
