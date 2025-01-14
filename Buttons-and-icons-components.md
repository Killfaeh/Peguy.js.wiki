### Button

```javascript
// Create button.
var myButton = new Button('Click me!');

// Define the events triggered by the button.
myButton.onAction = function()
{
	// Do something
};
```
Test it (link)

### ButtonsMenu

```javascript
var actionsList = [];

for (var i = 0; i < 5; i++)
{
	actionsList.push({ name: 'Button ' + i, action: function() 
	{
		// Do something
	} });
}

// Create buttons menu.
var buttonsMenu = new ButtonsMenu(actionsList);
```
Test it (link)

### IconsMenu

```javascript
var iconsMenuParam = [ 
	{ 
		name: 'camera', 
		iconFile: 'icons', 
		iconName: 'camera-icon', 
		toolTip: 'Camera icon', 
		action: function() 
		{ 
			// Do something
		} 
	}, 
	{ 
		name: 'plus', 
		iconFile: 'icons', 
		iconName: 'plus-icon', 
		toolTip: 'Plus icon', 
		action: function() 
		{ 
			// Do something
		} 
	}, 
	{ 
		name: 'minus', 
		iconFile: 'icons', 
		iconName: 'minus-icon', 
		toolTip: 'Minus icon', 
		action: function() 
		{ 
			// Do something
		} 
	} 
];

var iconsMenu = IconsMenu(iconsMenuParam, 30); 
```
Test it (link)

### IDIcon

```javascript
var firstname = 'Suisei';
var name = 'Killfaeh';
var imgUrl = 'url/to/an/image.jpg';
var img = new Component('<img title="Avatar" src="' + imgUrl + '" />');

var idIconWithNoImg = IDIcon(firstname, name, null); 
var idIconWithImg = IDIcon(firstname, name, img); 
```
Test it (link)

### ToolsBar

```javascript
var iconsParam = [ 
	{ 
		name: 'camera', 
		iconFile: 'icons', 
		iconName: 'camera-icon', 
		toolTip: 'Camera icon', 
		onSelect: function() 
		{ 
			// Do something
		} 
	}, 
	{ 
		name: 'plus', 
		iconFile: 'icons', 
		iconName: 'plus-icon', 
		toolTip: 'Plus icon', 
		onSelect: function() 
		{ 
			// Do something
		} 
	}, 
	{ 
		name: 'minus', 
		iconFile: 'icons', 
		iconName: 'minus-icon', 
		toolTip: 'Minus icon', 
		onSelect: function() 
		{ 
			// Do something
		} 
	} 
];

var toolsBar = ToolsBar(iconsParam, 30); 
```
Test it (link)

### EditCommandsBar

```javascript
// Create an edit command bar.
var editCommandsBar = new EditCommandsBar();

// Define the events triggered by the edit command bar.
editCommandsBar.onCloseWhileNotSaved = function($callback)
{
	// Do something

	$callback(false);
};

editCommandsBar.onEditModeOn = function($callback)
{
	// Do something
};

editCommandsBar.onEditModeOff = function($callback)
{
	// Do something
};

editCommandsBar.onSave = function($callback)
{
	// Do something

	$callback(true);
};
```
Test it (link)
