In Péguy.js, all GUI objects inherit from the same basic object: **Component**.</br>
This object itself inherits from javascript's native **Node** object. Objects inheriting from **Component** can therefore all be manipulated as DOM nodes.</br>

**Component** supports both HTML and SVG tags.

## Basic component structure

```javascript
function MyComponent()
{
	////////////////
	// Attributes //
	////////////////
	
	// HTML code of the component
	// It must have a single root node, in this case the div tag with class myComponent
	var html = '<div class="myComponent" >'
			+ '<h1 id="title" class="title" >My component</h1>'
			+ '<p id="description" class="description" >This is my first component</p>'
		+ '</div>';
		
	// A Component instance is created
	// This instance converts the HTML code into usable DOM
	var component = new Component(html);
		
	/////////////
	// Extends //
	/////////////

	// We establish the inheritance relationship between component (the parent) and the customized component this (child).
	var $this = utils.extend(component, this);
	return $this;
}
	
// At the end of the Javascript file, we signal to the loading module that the file has finished loading.
if (Loader !== undefined && Loader !== null)
	Loader.hasLoaded("myComponent");
```