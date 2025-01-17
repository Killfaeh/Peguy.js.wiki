```javascript
// Create menu bar
var menuBar = new MenuBar();

// Create menus

for (var i = 0; i < 5; i++)
{
	var menu = new MenuItem('Menu ' + i);
	menuBar.addElement(menu);

	// Create items

	for (var j = 0; j < 5; j++)
	{
		var item = new MenuItem('Item ' + j);

		// Define events triggered by the item
		item.onAction = function()
		{
			// Do something
		};

		menu.addElement(item);
	}

	menu.addElement(MenuSeparator());

	for (var j = 0; j < 5; j++)
	{
		var item = new MenuItem('Item ' + (j+5));

		// Define events triggered by the item
		item.onAction = function()
		{
			// Do something
		};

		menu.addElement(item);
	}

}
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/MenuBar.html)