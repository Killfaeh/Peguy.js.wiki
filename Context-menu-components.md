### ContextMenu

```javascript
Events.addContextMenuEvent(function($event)
{
	Events.preventDefault($event); // Prevent default behavior of the browser
	var mousePosition = PEGUY.mousePosition($event);

	// Build a custom context menu.
	var contextMenu = new ContextMenu(mousePosition.x, mousePosition.y);

	// Build menu items.

	for (var i = 0; i < 5; i++)
	{
		var item = new MenuItem('Item ' + i);

		item.onAction = function()
		{
			// Do something
		};

		contextMenu.addElement(item);
	}

	// No need to append the context menu. It appends itself to the main node.
});
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/ContextMenu.html)

### ContextPalette

```javascript
Events.addContextMenuEvent(function($event)
{
	Events.preventDefault($event); // Prevent default behavior of the browser
	var mousePosition = PEGUY.mousePosition($event);

	var colorsList = [ 'rgb(255, 0, 0)', '#FFFF00', 'rgb(0, 255, 0)', 'rgb(0, 255, 255)', 'rgb(0, 0, 255)', 'rgb(255, 0, 255)' ];

	// Create a context palette.
	var contextPalette = new ContextPalette(mousePosition.x, mousePosition.y, colorsList);

	// Define the events triggered by the context palette.
	contextPalette.onAction = function($color)
	{
		// Do something
	};

	// No need to append the context palette. It appends itself to the main node.
});
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/ContextPalette.html)

### ContextPanel

```javascript
Events.addContextMenuEvent(function($event)
{
	Events.preventDefault($event); // Prevent default behavior of the browser
	var mousePosition = PEGUY.mousePosition($event);

	var html = '<h2>My context panel</h2><p>You can put everything you want in this panel.</p>';

	// Create a context panel.
	var contextPanel = new ContextPanel(html);

	// Set position of the context panel
	contextPanel.setPosition(mousePosition.x, mousePosition.y);

	PEGUY.appendToScreen(contextPanel);
});
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/ContextPanel.html)
