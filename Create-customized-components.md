In Péguy.js, all GUI objects inherit from the same basic object: **Component**.</br>
This object itself inherits from javascript's native **Node** object. Objects inheriting from **Component** can therefore all be manipulated as DOM nodes.</br>

**Component** supports both HTML and SVG tags.

## Basic component structure

```javascript
function MyComponent()
{
	////////////////
	// Attributes //
	////////////////
	
	// HTML code of the component
	// It must have a single root node, in this case the div tag with class myComponent
	var html = '<div class="myComponent" >'
			+ '<h1 id="title" class="title" >My component</h1>'
			+ '<p id="description" class="description" >This is my first component</p>'
		+ '</div>';
		
	// A Component instance is created
	// This instance converts the HTML code into usable DOM
	var component = new Component(html);
		
	/////////////
	// Extends //
	/////////////

	// We create the inheritance relationship between component (the parent) and the customized component this (child).
	var $this = utils.extend(component, this);
	return $this;
}
	
// At the end of the Javascript file, we signal to the loading module that the file has finished loading.
if (Loader !== undefined && Loader !== null)
	Loader.hasLoaded("myComponent");
```

The **html** variable contains the component's HTML code. It is passed as a parameter when the **component** object is created. The component converts the HTML code into usable DOM.</br>

The line var **$this = utils.extend(component, this);** create the inheritance link between the **component** object and the custom component. All inheritance links are declared in this way in Péguy.js. The first parameter is the parent object of the inheritance relationship, the second parameter is the child object, which will always be **this**.
To ensure that the inherited object is returned, don't forget the instruction **return $this;**.</br>

To avoid bad surprises with the **this** keyword, whose meaning changes depending on the block where it's used, and to always be able to call the custom object within your own code, it's always the **$this** variable that should be called in methods.</br>

The Javascript file must end with these 2 lines.

```javascript
if (Loader !== undefined && Loader !== null)
	Loader.hasLoaded("myComponent");
```

These 2 lines signal to the loading module that the Javascript file has finished loading and trigger the **onLoad** event.</br>
The name passed as a parameter must be unique in the list of static resources, otherwise the resource will not load. The first resource loaded with this name will be retained.

## The _id_ attribute in HTML code

The **id** attribute of HTML tags (and more generally XML tags) must have a unique value throughout the DOM of the web page in order to work.</br>
The **id** attribute can be used in the HTML code of a component, but a component can be called up and displayed several times, which would duplicate the same id value as many times. It would then no longer be unique.</br>

To fix this issue, the id values you enter in the component's HTML code are not the definitive values that will be present in the DOM.</br>
Each **Component** instance has a unique number, and this number is concatenated with the id value you have entered in the final DOM. This ensures the uniqueness of the id within the global DOM.</br>
For example, if you enter an id whose value is _title_ and the component has the number _44_ (calculated automatically), the node id in the final DOM will be _title44_.</br>

**Please note! To work correctly, the id value you enter must still be unique inside the component's HTML code.**</br>

There are 2 consequences to that:
* The first is that ids cannot be used in style sheets. Nodes must only be referenced with classes.</br>If you have a node with _title_ as value id and you want to apply a specific style to it, you must also add a class with _title_ as value to it and use this class in the style sheet.
* Secondly, it is not possible to use the instruction **document.getElementById('title');** to get the node. The **Component** object has a method that replaces it.</br>In the example of the node with the _title_ id, you have to write **component.getById('title');** to get it.

## Add events

The Péguy.js framework has its own event management mechanism, designed to block the native event propagation system, which is mostly a nuisance.</br>

To add an event to a node, set the **on[Event name beginning with a capital letter]** property. For example **onClick** instead of **onclick**.

## Events common to mouse and touchscreens

```javascript
// Triggered when you click a mouse button
// or when you tip the touchscreen
component.getById('myNode').onClick = function($event)
{
	// Do something...
};

// Triggered when a mouse button is down
// or when you put a finger on the screen
component.getById('myNode').onMouseDown = function($event)
{
	// Do something...
};
	
// Triggered when you move the mouse
// or when you slide a finger across the touchscreen
component.getById('myNode').onMouseMove = function($event)
{
	// Do something...
};

// Triggered when a mouse button is released
// or when a finger is removed from the touchscreen
component.getById('myNode').onMouseUp = function($event)
{
	// Do something...
};
```

## Mouse-specific events

```javascript
// Triggered when a mouse button is double clicked
component.getById('myNode').onDblClick = function($event)
{
	// Do something...
};

// Triggered when the cursor enter into the node
component.getById('myNode').onMouseOver = function($event)
{
	// Do something...
};

// Triggered when the cursor move out of the node
component.getById('myNode').onMouseOut = function($event)
{
	// Do something...
};
	
// Displays a tooltip when the cursor enters the node
component.getById('myNode').onToolTip = "Tooltip content";
	
// Triggered by right-clicking to display the context menu
component.getById('myNode').onContextMenu = function($event)
{
	// Do something...
};

///////////////////
// Drag and drop //
///////////////////

// Triggered when node begins to move as part of a drag & drop operation
component.getById('myNode').onDragStart = function($event)
{
	// Do something...
};

// Triggered when node is being moved as part of a drag & drop operation
component.getById('myNode').onDrag = function($event)
{
	// Do something...
};

// Triggered when node movement is stopped by a drag-and-drop operation
component.getById('myNode').onDragEnd = function($event)
{
	// Do something...
};

// Triggered when an element is dragged into the node
component.getById('myNode').onDragEnter = function($event)
{
	// Do something...
};

// Triggered when an element hovers over the node via drag & drop
component.getById('myNode').onDragOver = function($event)
{
	// Do something...
};

// Triggered when an element is dragged out of the node
component.getById('myNode').onDragLeave = function($event)
{
	// Do something...
};

// Triggered when an element is dropped into the node by drag and drop
component.getById('myNode').onDrop = function($event)
{
	// Do something...
};
```

## Touchscreen-specific events

```javascript
// Triggered on start of tactile movement
component.getById('myNode').onGestureStart = function($event)
{
	// Do something...
};

// Triggered by tactile movement
component.getById('myNode').onGestureChange = function($event)
{
	// Do something...
};
	
// Triggered when tactile movement ends
component.getById('myNode').onGestureEnd = function($event)
{
	// Do something...
};
```

## Keyboard events

```javascript
// Triggered when a keyboard key is pressed
component.getById('myNode').onKeyDown = function($event)
{
	// Do something...
};

// Triggered when a keyboard key is released
component.getById('myNode').onKeyUp = function($event)
{
	// Do something...
};
```

If the node is an input tag (**<input type=“text” />** for example), the event declaration is sufficient.</br>

If the node is not an input tag, it must be activated for the keyboard event to be taken into account (this prevents all keyboard events from being triggered at the same time).

```javascript
component.getById('myNode').focus();
```

## Example of a custom component with events

```javascript
function MyComponent()
{
	////////////////
	// Attributes //
	////////////////

	var countClicks = 0;
	
	// HTML code of the component
	// It must have a single root node, in this case the div tag with class myComponent
	var html = '<div class="myComponent" >'
			+ '<h1 id="title" class="title" >My component</h1>'
			+ '<p id="description" class="description" >This is my first component</p>'
		+ '</div>';
		
	// A Component instance is created
	// This instance converts the HTML code into usable DOM
	var component = new Component(html);

	/////////////////
	// Init events //
	/////////////////
	
	component.getById('title').onClick = function()
	{
		countClicks++;
		component.getById('description').innerHTML = "I have been clicked " + countClicks + " times!";
	};
		
	/////////////
	// Extends //
	/////////////

	// We create the inheritance relationship between component (the parent) and the customized component this (child).
	var $this = utils.extend(component, this);
	return $this;
}
	
// At the end of the Javascript file, we signal to the loading module that the file has finished loading.
if (Loader !== undefined && Loader !== null)
	Loader.hasLoaded("myComponent");
```