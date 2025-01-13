Péguy.js has its own Javascript event system. <br/>
It prevents the triggering of events attached to nodes which contain the node that triggered the current event. 
This makes event management easier than with the native system.

## Events on components

There are 2 ways of attaching events to a node : the single event and the array of events.<br/>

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

To attach an array of events triggrered by the same type of event you need to declare an array on the node named after the event type in camel case. Then you need to add all the triggered functions to this array.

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

## Global events
