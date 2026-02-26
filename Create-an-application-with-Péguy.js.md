# Minimal framework initialization code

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
			// Examples : 
			Loader.addSVG('/path/image.svg', 'mySVGimage');
			Loader.addStyle('/path/styleSheet.css', 'myStyleSheet');
			Loader.addScript('/path/script.js', 'myScript');
			Loader.addComponent('/path/componentStyleSheet.css', '/path/componentScript.js', 'myComponent');
				
			// Redefining the this.onload function
			// It will be triggered when the framework and the additional resources declared above are loaded.
			Loader.onload = function()
			{ 
				console.log("Hello! I have finished to load Péguy.js! ");
				document.getElementById('screen').innerHTML = "<p>Hello! I have finished to load Péguy.js! </p>";
					
				// Application code
				// Usually a simple entry point
				// ...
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