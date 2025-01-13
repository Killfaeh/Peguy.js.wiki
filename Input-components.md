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

### inputCheckBox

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

checkBoxList, 
radioList, 
switch,
select, 
comboBox, 
inputSearch, 
autoCompleteKeyValue, 
inputFile, 
slider, 