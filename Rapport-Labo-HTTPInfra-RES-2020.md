# Labo HTTPInfra RES 2020
## Auteurs: Matthieu Burguburu & Clarisse Fleurimont
### Intro
Les webcasts proposés pour ce labo ont été suivis le plus possible, simplement en utilisant quand applicable des images, scripts etc... mis à jour.

### Step 1: Static HTTP server with apache httpd
Le code de cette étape est disponible dans la branche ```fb-matt989253-apache-static.```\
Pour la première étape, nous sommes partis d'une image de php (en version 7.2 avec apache) pour notre image docker. Ensuite, nous copions simplement le contenu du dossier ```content/```  dans ```/var/www/html/```. Le dossier ```content/``` contient un fichier nommé index.html, une feuille de style ainsi qu'un dossier d'images qui seront automatiquement servies par le serveur apache.

### Step 2: Dynamic HTTP server with express.js
Le code de cette étape est disponible dans la branche ```fb-matt989253-express-dynamic.```\
Pour la deuxième étape, nous rajoutons une nouvelle image docker à notre repo. Celle-ci est basée sur ```node:12.16.3```. On copie ensuite le contenu de ```src/```dans ```/opt/app```, puis exécutons la commande ```node /opt/app/index.js``` qui indique au serveur node quel contenu servir. Nous utilisons le package ```chance```comme dans les webcasts, mais rendons une liste d'animaux ainsi que leur habitat à la place d'une liste d'élèves.

### Step 3: Reverse proxy with apache (static configuration)
Le code de cette étape est disponible dans la branche ```fb-apache-reverse-proxy```\
Pour la troisième étape, nous rajoutons une nouvelle image docker à notre repo. Celle-ci est basée sur ```php:7.2-apache```. Comme dans les webcasts, nous copions le contenu de ```conf/```dans ```/etc/apache2```, qui contient le dossier ```sites-available/``` dans lequel se trouvent les fichiers de configuration de nos sites. L'alias DNS défini comme nom de serveur est ```demo.res.ch```. Le chemin pour accéder au contenu dynamique est ```/api/animals/``` qui mène au serveur dont l'adresse IP doit être ```172.17.0.3```, sur le port ```3000```. Le chemin pour accéder au contenu statique est ```/```qui mène au serveur dont l'adresse IP doit être ```172.17.0.2```, sur le port ```80```.

### Step 4: AJAX requests with JQuery
Le code de cette étape est disponible dans la branche ```fb-ajax-jquery```\
Pour la quatrième étape, comme dans les webcasts, nous ajoutons des scripts dans le code HTML, un pour importer ```jquery``` (nous utilisons la version 3.5.1), ainsi qu'un autre qui exécutera nos requêtes AJAX et updatera le DOM. Une balise ```<p>``` a été ajoutée sous le titre de la page statique avec un ```id="animals"``` pour pouvoir facilement changer son contenu depuis le script javascript. Celui-ci prend simplement la première entrée du tableau Json reçu du serveur dynamique et l'affiche sous le titre.\
Le contenu du tableau Json est maintenant pseudo-randomisé afin d'afficher des facts sur des animaux ne venant pas que de l'océan!

### Step 5: Dynamic reverse proxy configuration