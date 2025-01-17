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
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/ListBox.html)

### LabelList

```javascript
// Create a label list
var labelList = LabelList();

// Add a label
labelList.addLabel(new Label('Label name'));
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/LabelList.html)