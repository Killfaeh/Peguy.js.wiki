### ListBox

```javascript
var listBox = new ListBox();
listBox.setEditMode(true);

for (var i = 0; i < 5; i++)
{
	var listBoxItem = new ListItem('<span>' + 'Item ' + i + '</span>');
	listBox.addElement(listBoxItem);
}
```
Test it (link)

### LabelList

```javascript
// Create a label list
var labelList = LabelList();

// Add a label
labelList.addLabel(new Label('Label name'));
```
Test it (link)