Péguy.js has its own Javascript event system. <br/>
It prevents the triggering of events attached to nodes which contain the node that triggered the current event. 
This makes event management easier than with the native system.

## Events on components

There are 2 ways of attaching events to a node : the single action and the array of actions.<br/>

To attach a simple event to a node, you need to declare a method named after the event type in camel case on the node.

Example:
```javascript
var myNode = new Component('<div></div>');

// When the user click on the node
myNode.onClick = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};
```

To attach an array of actions triggrered by the same type of event you need to declare an array on the node named after the event type in camel case. Then you need to add all the triggered actions to this array.

Example:
```javascript
var myNode = new Component('<div></div>');

// When the user click on the node
myNode.onClick = [];

myNode.onClick.push(function($event)
{
	// $event is a native Event object
	// Do something 1
	// ...
});

myNode.onClick.push(function($event)
{
	// $event is a native Event object
	// Do something 2
	// ...
});
```

### List of available events

**Mouse events:** onClick, onDblClick, onMouseDown, onMouseMove, onMouseUp, onMouseWheel, onContextMenu<br/>
**Keyboard events:** onKeyDown, onKeyUp<br/>
**Drag & drop events:** onDrag, onDragStart, onDragEnd, onDragOver, onDragEnter, onDragLeave, onDragExit, onDrop<br/>
**Touch events:** onGestureStart, onGestureChange, onGestureEnd<br/>
**Browser events:** onBlur, onFocus<br/>
<!-- **Graphic palette:** onPointerDown, onPointerMove, onPointerUp<br/> On verra ça plus tard, quand j'aurai fait un vrai projet avec -->
<!-- Raccourcis clavier -->

<!-- Cas particulier des événements clavier -->

### Keyboard events

Keyboard events are triggered at the root level of the DOM tree. So, you need to give the focus to the component which needs to triggered some actions with the keyboard events.

Example:
```javascript
var myNode = new Component('<div></div>');

// When the user click on the node
myNode.onKeyDown = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

myNode.focus();
```

You can remove the focus from the component by using the *blur* method or by giving the focus to another component.

Example:
```javascript
myNode1.blur(); // Remove the focus from myNode1

// or

myNode2.focus(); // Remove the focus from all other nodes and give the focus to myNode2
```

## Global events

Some times you will need to attach some events at the root level of the DOM tree. 
But Péguy.js attachs already many events at this level for its internal functioning. 
So, you can't attach these events the same than on other components.

