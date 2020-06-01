# Labo HTTPInfra RES 2020
## Auteurs: Matthieu Burguburu & Clarisse Fleurimont
### Intro
Les webcasts proposés pour ce labo ont été suivis le plus possible, simplement en utilisant quand applicable des images, scripts etc... mis à jour.

### Step 1: Static HTTP server with apache httpd
Le code de cette étape est disponible dans la branche fb-matt989253-apache-static.\
Pour la première étape, nous sommes partis d'une image de php (en version 7.2 avec apache) pour notre image docker. Ensuite, nous copions simplement le contenu du dossier ```content/```  dans ```/var/www/html/```. Le dossier ```content/``` contient un fichier nommé index.html, une feuille de style ainsi qu'un dossier d'images qui seront automatiquement servies par le serveur apache.

### Step 2: Dynamic HTTP server with express.js
Le code de cette étape est disponible dans la branche fb-matt989253-express-dynamic.\
Pour la deuxième étape, nous rajoutons une nouvelle image docker à notre repo. Celle-ci est basée sur ```node:12.16.3```. On copie ensuite le contenu de ```src/```dans ```/opt/app```, puis exécutons la commande ```node /opt/app/index.js``` qui indique au serveur node quel contenu servir. Nous utilisons le package ```chance```comme dans les webcasts, mais rendons une liste d'animaux ainsi que leur habitat à la place d'une liste d'élèves.

### Step 3: Reverse proxy with apache (static configuration)