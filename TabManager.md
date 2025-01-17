```javascript
// Create the tab manager
var tabManager = new TabManager();
tabManager.setEditMode(true);

// Create tabs

var tabIndex = 0;

for (var i = 0; i < 6; i++)
{
	var tabContent = new Component('<p>' + 'Content of tab ' + i + '</p>');
	var tab = new Tab('<span>' + 'Tab ' + i + '</span>', tabContent);
	tabManager.addTab(tab);
	tabIndex = i;
}
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/TabManager.html)