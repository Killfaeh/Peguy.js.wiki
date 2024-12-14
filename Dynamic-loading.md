The loading system offers the option of loading all the static resources of the project as soon as the framework is initialized, or loading them as and when required, in order to lighten the initial loading of the application.

## Dynamic loading of several additional static resources

The following code can be inserted anywhere in the project.

```javascript
	// Ajout des fichiers statiques supplémentaires
	Loader.addSVG('/chemin/image.svg', 'maNouvelleImageSVG');
	Loader.addStyle('/chemin/feuilleDeStyle.css', 'maNouvelleFeuilleDeStyle');
	Loader.addScript('/chemin/script.js', 'monNouveauScript');
	Loader.addComponent('/chemin/feuilleDeStyleDuComposent.css', '/chemin/scriptDuComposent.js', 'monNouveauComposent');
	
	// Redéfinir la fonction this.onload
	Loader.onload = function()
	{
		alert("Mes nouvelles ressources sont chargées ! ");
		
		// Instructions à exécuter après chargement des nouvelles ressources
		// ...
	};
	
	// Déclenchement du chargement des nouvelles ressources
	Loader.load();
```