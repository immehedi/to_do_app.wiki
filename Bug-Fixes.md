There were two bugs in the code. Here are details of them:

1. First one was simple typing mistake, specifically in the JS Folder- controller.js file,line number 95, function name ‘AdddItem’ was corrected to ‘AddItem’.

2. Second one involves an introduction of potential conflict between duplicate IDs. It was necessary to change the code so that our app creates an unique id every time user makes an entry. Below is the code that was added to JS folder- store.js file from line number 106 to 119 which generates an Unique ID: 

````
   while(1){
    var newId = Math.floor(Math.random() * 900000) + 100000;
    var hasId = false;
    todos.forEach(element => {
     if(element.id == newId){
      hasId = true;
      return;
     }
    });
    if(hasId == false){
     updateData.id = newId;
     break;
    }
   }
````