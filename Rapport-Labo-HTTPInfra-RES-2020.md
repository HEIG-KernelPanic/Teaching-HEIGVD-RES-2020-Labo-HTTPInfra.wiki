# Labo HTTPInfra RES 2020
## Auteurs: Matthieu Burguburu & Clarisse Fleurimont
### Introduction
Les webcasts proposés pour ce labo ont été suivis de la manière la plus proche possible, simplement en mettant à jour les images, scripts etc... quand c'était possible.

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
Le code de cette étape est disponible dans la branche ```fb-dynamic-configuration```
Pour la cinquième étape, nous suivons à nouveau les webcasts et modifions notre image Docker de reverse proxy. Nous copions maintenant un nouveau fichier nommé ´´´apache2-foreground´´´. Ce script a passablement changé depuis la création des webcasts, cependant il suffit de le copier depuis le github de l'image docker php et de la modifiée de la même manière que dans les webcasts.
Nous y affichons donc les IP de l'app statique et de la dynamique, et nous exécutons la commande php sur un nouveau fichier nommé ´´´config-templates.php´´´, que nous copierons aussi depuis le dossier ´´´templates´´´ dans ´´´/var/apache2/templates´´´, et redirigeons le résultat d'exécution du script PHP dans le fichier situé sous ´´´/etc/apache2/sites-available/001-reverse-proxy.conf´´´, qui n'est autre que le fichier de configuration du VirtualHost de notre reverse proxy. Ce script génère le même contenu que à l'étape précédente, à la différence qu'il récupère les variables d'environnement nommées ´´´DYNAMIC_APP´´´ et ´´´STATIC_APP´´´ qui doivent contenir les addresses IP des containeurs Docker respectifs. Ces variables d'environnement doivent être déclarées lors de l'exécution du container docker du reverse proxy sous la forme suivante: ´´´172.17.0.x´´´. 

### Step 6: Load balancing - multiple server nodes
Le code de cette étape est disponible dans la branche ´´´fb-load-balancer´´´.\
Pour cette étape, nous modifions notre Dockerfile de l'image du reverse proxy. Nous étendons la commande ´´´RUN a2enmod´´´ pour activer 2 nouveaux modules: ´´´proxy_balancer´´´ ainsi que ´´´lbmethod_byrequests´´´. Le premier permet de créer différents groupes de Proxy entre lesquels le traffic sera réparti pour un même chemin, et le deuxième nous permet de choisir comment équilibrer la charge: nous utilisons ´´´byrequests´´´, qui réparti la charge selon un ´´´round-robin´´´ pour chaque requête.\
Nous ajoutons donc du code PHP récupérant les IP de deux serveurs dynamiques et deux serveurs statiques pour prouver que le load balancing fonctionne, mais il serait possible (en rajoutant des variables d'environnement et des ´´´BalanceMember´´´ d'avoir plus que deux nodes pour chaque serveur.

### Step 7: Load balancing round robin vs sticky sessions
Le code de cette étape ests disponible dans la branche ´´´fb-sticky-sessions´´´
Pour cette étape (la dernière que nous avons effectuée), nous modifions à nouveau le Dockerfile de l'image du reverse proxy. Nous ajoutons un nouveau module à la commande ´´´RUN a2enmod´´´´: le module ´´´headers´´´ nous permettant de modifier les headers de nos requêtes. Nous utiliserons ceci pour placer un cookie avec l'id de la node avec laquelle la session actuelle doit interagir. Pour cela, nous avons nommé nos routes et changé le ´´´ProxySet´´´ de ´´´lbmethod=byrequests´´´ (round-robin) à ´´´stickysession=ROUTEID´´´, pour le serveur statique. Le server dynamique reste, comme demandé, en round-robin.\
Cette technique vient tout droit de la page de documentation Apache ´´´https://httpd.apache.org/docs/2.4/mod/mod_proxy_balancer.html´´´