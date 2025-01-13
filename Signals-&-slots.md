Péguy.js has a signals and slots system. 

Connect a function to a slot and a node.<br/>
If the node is not attached in the DOM tree, the slot can't be triggered.

```javascript
var myNode = new Component('<div></div>');

Events.connect('slotName', function() 
{
	// Do something
	// ...
}, myNode);
```

Connect a function to a slot but no node.<br/>
Slots which are not connected to a node are always triggered when they are called.

```javascript
Events.connect('slotName', function() 
{
	// Do something
	// ...
}, null);
```

You can add several function to a same slot.<br/>

Unconnect a slot.

```javascript
var myFunction = function()
{
	// Do something
	// ...
};

Events.unconnect('slotName', myFunction);
```
Unconnect all slot.

```javascript
Events.unconnectAll();
```

Emit a signal which will trigger the functions stored in the slot.

```javascript
var args = [arg0, arg1, arg2];

Events.emit('slotName', args);
```