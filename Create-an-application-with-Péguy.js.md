# Minimal framework initialization code

`
<!DOCTYPE html>
	<html>
		<head>
			<meta charset="utf-8" />
			
			<!-- Désactiver les comportements natifs indésirables des mobiles -->
			<meta name="viewport" content="width=device-width, initial-scale=1" />
			<meta name="viewport" content="width=device-width, minimum-scale=1" />
			<meta name="viewport" content="width=device-width, maximum-scale=1" />
			<meta name="apple-mobile-web-app-capable" content="yes" />
			<meta name=“viewport” content=”initial-scale=1, viewport-fit=cover”>
			
			<title>Ma super application</title>
			
			<!-- Style de la page HTML affichée pendant le chargement du framework et autres contenus, à adapter selon les besoins -->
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
		
		<!-- Racine du DOM, la présence de l'id "main" est obligatoire -->
		<body id="main">
	
			<!-- Zone d'écran principal de l'application, la présence de l'id "screen" est obligatoire -->
			<div id="screen">
				<!-- Ici, vous écrivez le HTML que vous voulez -->
				<p>Chargement en cours...</p>
			</div>
			
			<!-- Chargement du Loader qui permet d'initialiser le framework ensuite -->
			<script src='../JanusJS/Loader.js?token=0' ></script>
			
			<script type="text/javascript" >
	
				// Instanciation du Loader
				// La variable doit obligatoirement s'appeler "Loader".
				var Loader = new Loader('../', 'Default');
				
				// Ici on déclare les ressources statiques supplémentaires à faire charger par le Loader
				// Exemples : 
				Loader.addSVG('/chemin/image.svg', 'monImageSVG');
				Loader.addStyle('/chemin/feuilleDeStyle.css', 'maFeuilleDeStyle');
				Loader.addScript('/chemin/script.js', 'monScript');
				Loader.addComponent('/chemin/feuilleDeStyleDuComposent.css', '/chemin/scriptDuComposent.js', 'monComposent');
				
				// Redéfinir la fonction this.onload
				// Elle sera déclenchée lorsque le framework ainsi que les ressources supplémentaires déclarée juste au dessus seront chargés.
				Loader.onload = function()
				{ 
					console.log("Hello ! J'ai fini de charger JanusJS ! ");
					document.getElementById('screen').innerHTML = "<p>Hello ! J'ai fini de charger JanusJS ! </p>";
					
					// Code de l'application
					// Généralement il s'agit d'un simple point d'entrée
				}; 
				
				// On ne lance le chargement du framework que lorsque la page HTML qui héberge l'application a fini de charger
				window.onload = function()
				{
					Loader.load();
				}; 
	
			</script>
			
		</body>
	</html>
`