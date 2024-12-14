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
			var Loader = new Loader('path/to/', 'Default');

			// Loading optional library modules.
			Loader.addModules(['kanban', 'contentEditable', 'math', 'charts', 'nodes', 'canvas2D']); // All available modules
				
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