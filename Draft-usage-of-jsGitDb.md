## Connect
```javascript
var jsGitDb = new JsGitDb();

jsGitDb
  .authenticate()
  .onLocalDBReady(function(err){
  })
  .onRemoteConnected(function(err){
  })
```

## Save element
```javascript
var jsGitDb = new JsGitDb();

var element = {
  parentId: "d34df3fds3"
  title: "test title",
  text: "text"
  tags: [1, 2, 3, 4]
}

jsGitDb
  .set(element)
```
