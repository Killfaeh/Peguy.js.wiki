```javascript
// Create the tree
var ordered = false;
var tree = new Tree(ordered);
tree.setEditMode(true);

// Create content

var leafIndex = 0;

for (var i = 0; i < 5; i++)
{
	// Create a branch

	var branch = new TreeBranch('Branch ' + i, ordered);
	tree.addElement(branch);

	for (var j = 0; j < 5; j++)
	{
		// Create a leaf

		var leaf = new TreeLeaf('Leaf ' + leafIndex, ordered);
		tree.addElement(leaf);
		branch.select();

		leafIndex++;
	}

	tree.deselectAll();
}
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/Tree.html)