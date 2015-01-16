If you find you are passing a  script via the taglib call as the userCommand field and then the _socketprocess page does not actually appear to connect properly ?. At this point view the source code look for var userCommand= within the javascript segment..

```
var userCommand="echo \u0022|Running : \u002fetc\u002finit.d\u002ftomcat stop\u0022\u003b\necho \
```

it should appear in a block as seen above if it has failed and the contents of this var is actually split across multiple lines (Chrome) actually points out its an invalid variable.. What needs to be done is to encodeAsJavaScript..

```
userCommand="${script1.encodeAsJavaScript()}"
```



Alternatively the nastier way would be to be ammended and to add \\n\ OR A hack that will append \\n\n to your line by line output would be 

```groovy
if (userCommand.contains('\n')) {
					String uc=''
					userCommand.split('\n').collect { if (it && it != "") { uc+=it.trim().replace('\"','\\"').replace('\'','\\\'')+'\\n\\\n'} }
					userCommand=uc
				}
```