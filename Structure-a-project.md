In theory, it's possible to integrate all the code into the redefinition of the **Loader**'s **onload** event. In practice, as Péguy.js is a framework for creating complex graphical applications, it's best to insert just one entry point and transfer all the code to custom components accompanied by an object that acts as conductor: the view manager. An application generally comprises several views. A view is a component that occupies the entire screen. Each view corresponds to a section or theme of the application.</br>

Framework initialization code with a view manager.

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8" />
			
		<!-- Disable annoying native mobile behaviors -->
		<meta name="viewport" content="width=device-width, initial-scale=1" />
		<meta name="viewport" content="width=device-width, minimum-scale=1" />
		<meta name="viewport" content="width=device-width, maximum-scale=1" />
		<meta name="apple-mobile-web-app-capable" content="yes" />
		<meta name=“viewport” content=”initial-scale=1, viewport-fit=cover”>
			
		<title>My great application</title>
			
		<!-- Style of the HTML page displayed during the framework loading, can be adapted as required. -->
		<style>
				
			#main, #screen
			{
				position: absolute;
				left: 0px;
				right: 0px;
				top: 0px;
				bottom: 0px;
					
				overflow: hidden;
					
				margin: 0px;
				padding: 0px;
					
				text-align: center;
				font-family: Arial;
			}
				
		</style>
			
	</head>
		
	<!-- DOM root, “main” id required. -->
	<body id="main">
	
		<!-- Main screen area, the “screen” id is required. -->
		<div id="screen">
			<!-- Here you write the HTML you want for the loading screen. -->
			<p>Loading...</p>
		</div>
			
		<!-- Load the Loader that initializes the framework. -->
		<script src='path/to/PeguyJS/Loader.js?token=0' ></script>
			
		<script type="text/javascript" >

			// You can declare some functions and global variables here.
			// ...
	
			// Loader instantiation
			// The variable must be called “Loader”.
			// The first parameter specifies the position of the styles folder. 
			// The second parameter specifies the style to be loaded.
			// Do not replace "var" with "let" or "const" here. Do whatever you want elsewhere.
			var Loader = new Loader('path/to/', 'Default');

			// Loading optional library modules.
			Loader.addModules(['kanban', 'contentEditable', 'codeEditor', 'math', 'charts', 'nodes', 'canvas2D', 'canvas3D']); // All available modules
				
			// Here we declare the additional static resources to be loaded by the Loader.
			// The view manager is a custom object, so it must be added here.
			Loader.addScript('path/ViewManager.js?token=' + Loader.getToken(), 'viewManager');
				
			// Redefining the this.onload function
			// It will be triggered when the framework and the additional resources declared above are loaded.
			Loader.onload = function()
			{ 
				console.log("Hello! I have finished to load Péguy.js! ");
				document.getElementById('screen').innerHTML = "<p>Hello! I have finished to load Péguy.js! </p>";
					
				// Application entry point
				// Instantiate and initialize the view manager
				viewManager = new ViewManager();
				viewManager.init();
				// You can also set automatic resizing for responsive design if required.
				viewManager.resize();
			}; 
				
			// The framework is loaded when the HTML page hosting the application has finished loading.
			window.onload = function()
			{
				Loader.load();
			}; 
	
		</script>
			
	</body>
</html>
```

## View manager

The view manager is not a framework object; it's something you have to create, as it depends entirely on your needs.</br>

Structure of a view manager :

```javascript
////////////////
// Views list //
////////////////

// The list of views must be accessible from anywhere, so it's a global constant.

var VIEWS = 
{
	VIEW0: 0,
	VIEW1: 1
};

////////////////////////
// View manager class //
////////////////////////

function ViewManager()
{
	////////////////
	// Attributes //
	////////////////

	// Declaration of view objects

	var view0;
	var view1;

	// Current view
	var viewId; // Its id
	var currentView; // Its object

	/////////////
	// Methods //
	/////////////

	//// Init ////

	this.init = function()
	{
		// Instantiation of views already loaded
		var view0 = new View0();

		// Select a starting view (a login screen, for example)
		this.changeView(VIEWS.VIEW0);
	};

	//// Display management ////

	// Redimensionnement de la vue en cours
	this.resize = function()
	{
		if (utils.isset(currentView))
			currentView.onResize();
	};

	// View management system
	this.changeView = function($view)
	{
		// If the view entered as a parameter is different, we change it, otherwise we do nothing.
		if ($view !== viewId)
		{
			viewId = $view;
				
			// We set the current view to null for views loaded asynchronously.
			currentView = null;

			switch(viewId)
			{
				// View already loaded and instantiated
				case VIEWS.VIEW0:
					Screen.setContent(view0); // View display
					currentView = view0;
					break;
					
				// Loading and displaying a view not yet loaded (dynamic loading)
				case VIEWS.VIEW1:
					
					Loader.useComponent('path/view1.css?token=' + Loader.getToken(), 'path/View1.js?token=' + Loader.getToken(), "view1", function()
					{
						view1 = new View1();
						Screen.setContent(view1); // View display
						currentView = view1;
						currentView.onResize();
						currentView.focus();
					});
					
					break;
			}
				
			// If the view is not loaded asynchronously
			if (utils.isset(currentView))
			{
				// Initial resizing
				currentView.onResize();
				// We give the focus to be able to manage keyboard events if needed
				currentView.focus();
			}
		}
	};
		
	/////////////////////////
	// Getters and setters //
	/////////////////////////
		
	// GET 
	
	this.getView = function() { return currentView; };
	
	var $this = this;
}
	
// At the end of the Javascript file, we signal to the loading module that the file has finished loading.
if (Loader !== undefined && Loader !== null)
	Loader.hasLoaded("viewManager");
```

## Views

A view is an object that inherits from **Component** and occupies the entire screen. It corresponds to an application screen (a login screen for example). </br>
View code is structured in the same way as any other custom component.

```javascript
function View0()
{
	////////////////
	// Attributes //
	////////////////

	var countClicks = 0;
	
	// HTML code of the component
	// It must have a single root node, in this case the div tag with class myComponent
	var html = '<div class="myComponent" >'
			+ '<h1 id="title" class="title" >My component</h1>'
			+ '<p id="description" class="description" >This is my first component</p>'
		+ '</div>';
		
	// A Component instance is created
	// This instance converts the HTML code into usable DOM
	var component = new Component(html);

	/////////////////
	// Init events //
	/////////////////
	
	component.getById('title').onClick = function()
	{
		countClicks++;
		component.getById('description').innerHTML = "I have been clicked " + countClicks + " times!";
	};

	this.onKeyDown = function($event)
	{
		console.log('Key code: ' + $event.keyCode);
			
		// Do something...
	};
		
	/////////////
	// Extends //
	/////////////

	// We create the inheritance relationship between component (the parent) and the customized component this (child).
	var $this = utils.extend(component, this);
	return $this;
}
	
// At the end of the Javascript file, we signal to the loading module that the file has finished loading.
if (Loader !== undefined && Loader !== null)
	Loader.hasLoaded("view0");
```