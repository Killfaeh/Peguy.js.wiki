```javascript

// Create NodesPanel
var width = 600;
var height = 600;
var nodesPanel = new NodesPanel(width, height);

// Create a node

var x = 100;
var y = 100;
var nodeItem = new NodeItem('Node name', x, y);
nodesPanel.getDisplayedPanel().addNode(nodeItem);

// Add input plugs to the node

var nodeInput1 = new NodeInput('input1', 'Input 1', 'text');
nodeItem.addInput(nodeInput1);
var nodeInput2 = new NodeInput('input2', 'Input 2', 'text');
nodeItem.addInput(nodeInput2);
var nodeInput3 = new NodeInput('input3', 'Input 3', 'text');
nodeItem.addInput(nodeInput3);

// Add output plugs to the node

var nodeOutput1 = new NodeOutput('output1', 'Output 1', 'number', 0);
nodeItem.addOutput(nodeOutput1);
var nodeOutput2 = new NodeOutput('output2', 'Output 2', 'number', 0);
nodeItem.addOutput(nodeOutput2);

```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/NodesPanel.html)