### Popup

```javascript
var html = '<h2>Hello world!</h2>' 
			+ '<p>I am a popup, the simplest popup type. <br />'
			+ 'You can put everything you want in me.</p>';

var popup = new Popup(html);

PEGUY.appendToScreen(confirmPopup);
```
Test it (link)

### InfoPopup

```javascript
var html = '<h2>Hello world!</h2>' 
			+ '<p>I am an info popup!</p>';

var infoPopup = new InfoPopup(html);

PEGUY.appendToScreen(confirmPopup);
```
Test it (link)

### ConfirmPopup

```javascript
// Create the confirm popup.

var html = '<h2>Confirm popup</h2>' 
			+ '<p>I am a confirm popup.</p>';

// If set to false, the confirm popup displays the buttons Ok and Cancel.
// If set to true, the confirm popup displays the buttons Yes and No.
var displayYesNo = false;

var confirmPopup = new ConfirmPopup(html, displayYesNo);

// Define the events triggered by the confirm popup.

confirmPopup.onOk = function()
{
	// Do something

	// return true is needed to close the popup.
	// You can return false to prevent closing the popup if an error raises.
	return true;
};

confirmPopup.onCancel = function()
{
	// Do something
};

PEGUY.appendToScreen(confirmPopup);
```
Test it (link)

### SavePopup

```javascript
// Create the save popup.

var html = '<h2>Save popup</h2>' 
			+ '<p>I am a save popup. Do you want to '
				+ '<ul style="text-align: left;" >'
					+ '<li>Save before closing ?</li>'
					+ '<li>Closing without saving ?</li>'
					+ '<li>Or just cancel ?</li>'
				+ '</ul>'
			+ '</p>';

var savePopup = new SavePopup(html);

// Define the events triggered by the save popup.

savePopup.onSave = function()
{
	// Do something

	// return true is needed to close the popup.
	// You can return false to prevent closing the popup if an error raises.
	return true;
};

savePopup.onDontSave = function()
{
	// Do something

	// return true is needed to close the popup.
	// You can return false to prevent closing the popup if an error raises.
	return true;
};

savePopup.onCancel = function()
{
	// Do something
};

PEGUY.appendToScreen(savePopup);
```
Test it (link)

### ImagePopup

```javascript
var url = 'url/to/an/image.jpg';

var imagePopup = new ImagePopup(url, 'My image');

PEGUY.appendToScreen(imagePopup);
```
Test it (link)

### SelectColorPopup

```javascript
// Create the select color popup.
var color = { r: 200, g: 20, b: 0 };
var selectColorPopup = new SelectColorPopup(color);

// Define the events triggered by the select color popup.

selectColorPopup.onOk = function()
{
	// Do something

	// return true is needed to close the popup.
	// You can return false to prevent closing the popup if an error raises.
	return true;
};

selectColorPopup.onCancel = function()
{
	// Do something
};

PEGUY.appendToScreen(selectColorPopup);
```
Test it (link)

### FreezeScreen

```javascript
var html = '<p>Please wait...</p>';

// Create a freeze screen.
var freezeScreen = new FreezeScreen(html);

PEGUY.appendToScreen(freezeScreen);
```
Test it (link)