Péguy.js has its own Javascript event system. <br/>
It prevents the triggering of events attached to nodes which contain the node that triggered the current event. 
This makes event management easier than with the native system.

## Table of content

1. [Events on components](#events-on-components)<br/>
	a. [List of available events](#list-of-available-events)<br/>
	b. [Keyboard events](#keyboard-events)
2. [Global events](#global-events)
3. [Generic keyboard shortcuts](#generic-keyboard-shortcuts)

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
So, you can't attach these events the same than on other components.<br/>

To attach events at the root level, you can use one of these methods.

```javascript

Events.addClickEvent(function($event) { /* Do something */ };
Events.addDblClickEvent(function($event) { /* Do something */ };
Events.addMouseDownEvent(function($event) { /* Do something */ };
Events.addMouseMoveEvent(function($event) { /* Do something */ };
Events.addMouseUpEvent(function($event) { /* Do something */ };
Events.addDragEvent(function($event) { /* Do something */ };
Events.addDragStartEvent(function($event) { /* Do something */ };
Events.addDragEndEvent(function($event) { /* Do something */ };
Events.addDragOverEvent(function($event) { /* Do something */ };
Events.addDragEnterEvent(function($event) { /* Do something */ };
Events.addDragLeaveEvent(function($event) { /* Do something */ };
Events.addDragExitEvent(function($event) { /* Do something */ };
Events.addDropEvent(function($event) { /* Do something */ };
Events.addContextMenuEvent(function($event) { /* Do something */ };
Events.addMouseWheelEvent(function($event) { /* Do something */ };
Events.addGestureStartEvent(function($event) { /* Do something */ };
Events.addGestureChangeEvent(function($event) { /* Do something */ };
Events.addGestureEndEvent(function($event) { /* Do something */ };
Events.addBlurEvent(function($event) { /* Do something */ };
Events.addFocusEvent(function($event) { /* Do something */ };

```

To remove events from the root level, you can use one of these methods.

```javascript

Events.removeClickEvent(function($event) { /* Do something */ };
Events.removeDblClickEvent(function($event) { /* Do something */ };
Events.removeMouseDownEvent(function($event) { /* Do something */ };
Events.removeMouseMoveEvent(function($event) { /* Do something */ };
Events.removeMouseUpEvent(function($event) { /* Do something */ };
Events.removeDragEvent(function($event) { /* Do something */ };
Events.removeDragStartEvent(function($event) { /* Do something */ };
Events.removeDragEndEvent(function($event) { /* Do something */ };
Events.removeDragOverEvent(function($event) { /* Do something */ };
Events.removeDragEnterEvent(function($event) { /* Do something */ };
Events.removeDragLeaveEvent(function($event) { /* Do something */ };
Events.removeDragExitEvent(function($event) { /* Do something */ };
Events.removeDropEvent(function($event) { /* Do something */ };
Events.removeContextMenuEvent(function($event) { /* Do something */ };
Events.removeMouseWheelEvent(function($event) { /* Do something */ };
Events.removeGestureStartEvent(function($event) { /* Do something */ };
Events.removeGestureChangeEvent(function($event) { /* Do something */ };
Events.removeGestureEndEvent(function($event) { /* Do something */ };
Events.removeBlurEvent(function($event) { /* Do something */ };
Events.removeFocusEvent(function($event) { /* Do something */ };

```

## Generic keyboard shortcuts

Some generic keyboard shortcuts are already implemented, so you just need to attach a function to them.

```javascript

// When the user push the keys ctrl+A (PC) or cmd+A
Events.selectAll = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

// When the user push the keys ctrl+C (PC) or cmd+C
Events.copy = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

// When the user push the keys ctrl+X (PC) or cmd+X
Events.cut = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

// When the user push the keys ctrl+V (PC) or cmd+V
Events.paste = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

// When the user push the keys ctrl+Z (PC) or cmd+Z
Events.undo = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

// When the user push the keys ctrl+shift+Z (PC) or cmd+shift+Z
Events.redo = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

// When the user push the keys ctrl+S (PC) or cmd+S
Events.save = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

// When the user push the keys ctrl+shift+S (PC) or cmd+shift+S
Events.saveAs = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

// When the user push the keys ctrl+W (PC) or cmd+W
Events.close = function($event)
{
	// $event is a native Event object
	// Do something
	// ...
};

```