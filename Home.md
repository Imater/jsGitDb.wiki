Welcome to the jsGitDb wiki!

[[Backlog]]

## Relationship in graph model

(Person{name: 'Peter'})-[r:Friend]->(Person{name: 'Lucy'})

### Add relationship
```Javascript
jsGitDb
  .node({ //new
    labels: ['Person'],
    props: {name: 'Peter'}
  })
  .know({
    labels: ['Friend'],
    props: {date: '10.10.2015'}
  })
  .node({
    id: '324kfd34' //exist
  })
  .add()
  .then( function(err, result){
    console.info(result);
    // {from: '3433fdd43', to: '324kfd34', relationship: '434de232'}
  });
```
### Get all frends on node
```Javascript
jsGitDb
  .node({id: "3433fdd43"})
  .know('Friend')
  .findAll() //only id, if true then all elements with props
  .then( function(err, result){
    console.info(result); // ['324kfd34']
  });
```
### Update props of existing element
```Javascript
jsGitDb
  .node({id: "3433fdd43"}, {text: "new text", title: "updated title"})
  .update() //only id, if true then all elements with props
  .then( function(err, result){
    console.info(result); 
    //{id: "3433fdd43", text: "new text", title: "updated title", name: "Peter"}
  });
```
