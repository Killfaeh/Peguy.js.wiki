The loading system offers the option of loading all the static resources of the project as soon as the framework is initialized, or loading them as and when required, in order to lighten the initial loading of the application.

## Dynamic loading of several additional static resources

The following code can be inserted anywhere in the project.

```javascript
// Adding new static resources
Loader.addSVG('path/image.svg', 'myNewSVGimage');
Loader.addStyle('path/styleSheet.css', 'myNewStyleSheet');
Loader.addScript('path/script.js', 'myNewScript');
Loader.addComponent('path/componentStyleSheet.css', 'path/componentScript.js', 'myNewComponent');
	
// Redefining the this.onload function
Loader.onload = function()
{
	alert("My new resources have been loaded! ");
		
	// Code to run after new resources loading
	// ...
};
	
// Start loading of the new resources
Loader.load();
```

## Dynamic loading of a single additional static resource

The following codes can be inserted anywhere in the project.

### Loading a vector image in SVG format

```javascript
Loader.useSVG('path/image.svg', 'myNewSVGimage', function() 
{
	alert("My new SVG image is loaded! ");
		
	// Code to run after new resource loading
	// ...
});
```

### Loading a style sheet

```javascript
Loader.useStyle('path/styleSheet.css', 'myNewStyleSheet', function() 
{
	alert("My new style sheet is loaded! ");
		
	// Code to run after new resource loading
	// ...
});
```

### Loading a Javascript file

```javascript
Loader.useScript('path/script.js', 'myNewScript', function() 
{
	alert("Moy new script is loaded! ");
		
	// Code to run after new resource loading
	// ...
});
```

### Loading a component

```javascript
Loader.useComponent('path/componentStyleSheet.css', 'path/componentScript.js', 'myNewComponent', function() 
{
	alert("My new component is loaded! ");
		
	// Code to run after new resource loading
	// ...
});
```