```javascript
// Create a drop files zone.

var acceptedFormats = []; // List of accepted MIME types. Accepts all formats if empty.

var dropFilesZone = new DropFilesZone(acceptedFormats);

// Define the events triggered by the drop files zone.

dropFilesZone.onAddFiles = function($filesList)
{
	// Define what append when files are added.
	// Can be a network request.
};

dropFilesZone.onRemoveFiles = function($filesList)
{
	// Define what append when files are removed.
	// Can be a network request.
};

dropFilesZone.onSelectFiles = function($filesList)
{
	// Define what append when files are selected.
};
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/DropFilesZone.html)