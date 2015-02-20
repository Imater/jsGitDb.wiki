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