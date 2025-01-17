```javascript
// If set to true, all other items are closed when opening one
// If set to false, user has to close other items manually
var openOneCloseAll = true;

var accordion = new Accordion(openOneCloseAll);

for (var i = 0; i < 5; i++)
{
	var itemContent = new Component('<div>' + "Content of item " + i + '</div>');
	var accordionItem = new AccordionItem('<span>' + "Item " + i + '</span>', itemContent);
	accordion.addElement(accordionItem);
}
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/Accordion.html)