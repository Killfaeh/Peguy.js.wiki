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

Test it (link)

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

Test it (link)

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

Test it (link)

radioList, 
switch,
select, 
comboBox, 
inputSearch, 
autoCompleteKeyValue, 
inputFile, 
slider, 