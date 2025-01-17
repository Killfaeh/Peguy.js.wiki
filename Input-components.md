### CheckBox

```javascript
// Create the check box.
var checkBox = new CheckBox(false, 30);

// Define the event triggered by the check box.
checkBox.onChange = function($checked)
{
	// Do something
};

// Set check state of the check box
checkBox.setChecked(true);

// Get check state of the check box
var checked = checkBox.isChecked();
```

[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/CheckBox.html)

### InputCheckBox

```javascript
// Create the input check box.
var isHTML = false; // Define if the displayed label supports HTML or not.
var inputCheckBox = new InputCheckBox('myCheckbox', 'My check box', false, isHTML);

// Define the events triggered by the input check box.
inputCheckBox.onChange = function($checked)
{
	// Do something
};

// Set check state of the input check box
inputCheckBox.setChecked(true);

// Get check state of the input check box
var checked = inputCheckBox.isChecked();
```

[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/InputCheckBox.html)

### CheckBoxList

```javascript
// Create the options list.

var checkBoxListOptions = [];

for (var i = 0; i < 6; i++)
{
	var checked = false;

	if (i%2 === 0)
		checked = true;

	checkBoxListOptions.push({ label: "Option " + i, name: i, checked: checked });
}

// Create the check box list.
var nbColumns = 2;
var checkBoxList = new CheckBoxList('checkBoxList', checkBoxListOptions, nbColumns, false);

// Define the events triggered by the check box list.
checkBoxList.onChange = function()
{
	// Do something
};

// Check or uncheck one option
checkBoxList.setChecked(3, true);

// Change entire state
checkBoxList.setState({ 0: false, 1: true, 2: false, 3: true, 4: false, 5: true });
```

[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/CheckBoxList.html)

### RadioList

```javascript
// Create the options list.

var radioListOptions = [];

for (var i = 0; i < 6; i++)
{
	var checked = false;

	radioListOptions.push({ label: "Option " + i, value: i, checked: checked });
}

// Create the radio list.

var currentValue = 1;
var nbColumns = 2;
var htmlSupport = false; // Define if HTML is supported in the labels

var radioList = new RadioList('radioList', radioListOptions, currentValue, nbColumns, htmlSupport);

// Define the events triggered by the radio list.

radioList.onChange = function()
{
	// Do something
};

// Check one option
radioList.setCurrentValue(3);
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/RadioList.html)

### Switch

```javascript
// Create the switch 
var switchInput = new Switch(false);

// Define the events triggered by the switch.
switchInput.onChange = function()
{
	// Do something
};
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/Switch.html)

### Select

```javascript
// Create option list

var options = [];

for (var i = 0; i < 5; i++)
{
	options.push({ name: 'Option ' + i, value: i });
}

// Create a select input
var select = new Select('select', options, 2);

// Define the events triggered by the select input.
select.onChange = function()
{
	// Do something
};

// Set the current value
select.setCurrentValue(3);
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/Select.html)

### ComboBox

```javascript
// Create option list

var options = [];

for (var i = 0; i < 5; i++)
{
	options.push({ name: 'Option ' + i, value: i });
}

// Create a combobox
var userCustomizedOption = true; // Define if user can enter an other option than those which are available.
var comboBox = new ComboBox('select', options, 2, userCustomizedOption, 20);

// Define the events triggered by the select input.
comboBox.onOpen = function()
{
	// Do something
};

comboBox.onClose = function()
{
	// Do something
};

// Set the current value
comboBox.setCurrentValue(3);
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/ComboBox.html)

### InputSearch

```javascript
var database = ['Red', 'Orange', 'Yellow', 'Green', 'Blue', 'Purple'];

// Create search field 
var inputSearch = InputSearch('text', 'Enter your search...'); 

// Define the events triggered by the search field.

inputSearch.onSearch = function($value)
{
	// Do something
};

inputSearch.onEmpty = function()
{
	// Do something
};
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/InputSearch.html)

### AutoCompleteKeyValue

```javascript
// Create the auto complete field.

var autoCompleteList = [ { key: 'amandine', value: 'Amandine' }, 
							{ key: 'arthur', value: 'Arthur' }, 
							{ key: 'dina', value: 'Dina' }, 
							{ key: 'myriam', value: 'Myriam' }, 
							{ key: 'rivo', value: 'Rivo' }, 
							{ key: 'vincent', value: 'Vincent' } ];

var autoComplete = new AutoCompleteKeyValue();
autoComplete.setList(autoCompleteList);

// Define the events triggered by the auto complete field.

autoComplete.onChange = function()
{
	// Do something
};

// Select value by key
autoComplete.selectByKey('vincent');
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/AutoCompleteKeyValue.html)

### InputFile

```javascript
var accept = '*/*'; // Accepted file types
var capture = null; // Define an other source than the harddrive like camera or microphone
var placeholder = 'Choose file...';
var name = 'myFileInput';
var multiple = false; // Define if it is allowed to select more than one file.

var inputFile = InputFile(accept, capture, placeholder, name, multiple); 
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/InputFile.html)

### Slider

```javascript
var min = 10;
var max = 200;
var currentValue = 100;

var slider = new Slider(min, max, currentValue);

// Define the events triggered by the slider.
slider.onChange = function()
{
	// Do something
};
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/Slider.html)
