### ColorPalette

```javascript
// Create color palette.

var colorsList = [ 'rgb(255, 0, 0)', '#FFFF00', 'rgb(0, 255, 0)', 'rgb(0, 255, 255)', 'rgb(0, 0, 255)', 'rgb(255, 0, 255)' ];

var colorPalette = new ColorPalette(colorsList);

// Define the events triggered by the color palette.
colorPalette.onChange = function()
{
	// Do something
};

// Select one color by value
colorPalette.selectByValue('rgb(0, 255, 0)');
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/ColorPalette.html)

### ColorPicker

```javascript
// Create color picker 
var colorPicker = new ColorPicker();

// Define the events triggered by the color picker.
colorPicker.onChange = function()
{
	// Do something
};

// Change selected color
colorPicker.setRGB(53, 5, 228);
colorPicker.setHSV(167, 84, 85);
colorPicker.setHex('FBE048');
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/ColorPicker.html)