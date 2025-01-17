```javascript
// Create kanban

var sorted = false;

var kanban = new Kanban(sorted);
kanban.setEditMode(true);

// Add content to the kanban

for (var i = 0; i < 5; i++)
{
	var kanbanColumn = new KanbanColumn('Column ' + i, false);
	kanban.addColumn(kanbanColumn);

	for (var j = 0; j < 10; j++)
	{
		var kanbanCard = new KanbanCard('Card ' + j, false);
		kanbanColumn.addCard(kanbanCard);
	}
}
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/Kanban.html)