Welcome to the jsGitDb wiki!

[[Backlog]]

## Relationship in graph model

(Person{name: 'Peter'})-[r:Friend]->(Person{name: 'Lucy'})

### Add relationship
```Javascript
jsGitDb
  .node('Person', {name: 'Peter'})
  .knows('Friend', {date: '10.10.2015'})
  .node('Person', {name: 'John'})
  .add()
  .then(function(err, result){
    console.info(result); // {from: '3433fdd43', to: '324kfd34', relationship: '434de232'}
  });
```
### Get all frends on node
```Javascript
jsGitDb
  .node('Person', "3433fdd43")
  .knows('Friend')
  .findAll()
  .then(function(err, result){
    console.info(result); // ['324kfd34']
  });
```
