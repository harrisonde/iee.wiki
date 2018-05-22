# Basic

1. ...
2. ...
3. ...

## Dispatcher

```js
    // Create
    window.Iee = Iee;
        
    // Define
    var dispatcher = new Iee({
        component: 'dispatcher'
    });

    // Message
    var payload = {
        event: 'confirm', 
        message: 'Did you get my message?',
    }
   
   // Dispatch
   dispatcher.message(payload);

```

## Receiver 

```js
    // Create
    window.Iee = Iee;
        
    // Define
    var receiver = new Iee({
        component: 'receiver'
    });

    // Message
    receiver.on('confirm', function(event){
        confirm(event.message)
    });

```