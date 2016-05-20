#Intro serveur web.

##Les 3 pages web sont stockées dans les dossiers suivants :

      - /var/www/wt10.ephec-ti.be/public_html/index.html
      - /var/www/intranet.wt10.ephec-ti.be/public_html/index.html
      - /var/www/b2b.wt10.ephec-ti.be/public_html/index.php

##Fonctionnement sur Docker :

##Installation d’Apache2 :

###Tout d’abord sur docker il nous faut installer un serveur http qui va s’occuper d’afficher nos différentes pages. Pour cela on installe le serveur Apache, ici il s’agit de la version 2. 

	- apt-get install apache2

Ensuite on peut tester que le serveur fonctionne bien en entrant l’adresse de notre vps sur un navigateur.

##Installation de php5

###Pour le moment notre serveur peut afficher des pages au format HTML, mais pour une partie plus dynamique il nous faut installer php5 sur notre serveur.

	- apt-get install php5

PHP est très très souvent couplé à un système de base de données : Mysql. Nous installons ici Mysql-server version 5. Vous verrez ci-après que nous allons également installer PHPMyAdmin. Il s'agit d'un script PHP qui permet de gérer ses bases de données Mysql de facon très simple.

	- apt-get install mysql-server

###Il faut ensuite définir un mot de passe.

Pour se connecter à Mysql : 

	- mysql –p

Pour quitter :

	- exit

phpMyAdmin (PMA) est une application Web de gestion pour les systèmes de gestion de base de données MySQL réalisée en PHP et distribuée sous licence GNU GPL. Pour cela on l’installe via la commande :

	- apt-get install phpmyadmin

##Configuration apache2 :

###1. Creation d’une page HTML 

On se déplace dans le dossier /var/www/wt10.ephec-ti.be/public_html/ grace à la commande # cd  /var/www/wt10.ephec-ti.be/public_html/ à l’intérieur de ce dossier on crée une page HTML nommée index.html via l’éditeur vi. 

       - vi index.html 

On y écrit le contenu de notre page. 

##2. Création d’une page intranet

On se déplace dans le dossier /var/www/intranet.wt10.ephec-ti.be/public_html/ et on y crée une nouvelle page index.html. Pour sécuriser l’accès par mot de passe il faut modifier les fichiers de configurations dans le dossier /etc/apache2/sites-available où l’on crée un nouveau fichier de configuration nommé intranet.wt10.ephec-ti.be.conf :
 
               - <VirtualHost *:80>
        	 - ServerAdmin webmaster@intranet.wt10.ephec-ti.be
        	 - ServerName intranet.wt10.ephec-ti.be			
       		 - ServerAlias www.intranet.wt10.ephec-ti.be
       		 - DocumentRoot /var/www/intranet.wt10.ephec-ti.be/public_html
       		 - ErrorLog ${APACHE_LOG_DIR}/error.log
                 - CustomLog ${APACHE_LOG_DIR}/access.log combined
        	 - <Directory /var/www/intranet.wt10.ephec-ti.be>
                   - AuthName Moi
                   - AuthType basic
                   - AuthUserFile /etc/apache2/users
                     - <Limit GET POST>coucou
              		- require valid-user
                     - </Limit>
       		 - </Directory>
               - </VirtualHost>

      - vim: syntax=apache ts=4 sw=4 sts=4 sr noet

- ServerAdmin webmaster@localhost, précise quel est le compte qui reçoit les messages.

- ServerName www.MonDomaine.edu, indique le nom ou l'alias avec lequel la machine est désignée. Par exemple, l'hôte ns1.MonDomaine.edu, peut avoir le nom d'alias www.MonDomaine.edu. Ce nom doit correspondre à une adresse IP, donc être renseigné dans un serveur DNS.

- DocumentRoot /var/www, indique l'emplacement par défaut des pages HTML quand une requête accède au serveur.

<Directory /var/www/intranet.wt10.ephec-ti.be> Pour des options sur ce dossiers
AuthName, définit ce qui sera affiché au client pour lui demander son nom et son mot de passe
AuthType, définit le mode d'authentification et d'encryptage “basic” avec HTTP/0 ou “MD5” par exemple avec HTTP/1.
AuthUserFile, définit le fichier qui contient la liste des utilisateurs et des mots de passe. Ce fichier contient deux champs (Nom d'utilisateur, Mot de passe crypté). Vous pouvez créer ce fichier à partir du fichier /etc/passwd (attention ! faille de sécurité. Il n'est pas forcément avisé d'avoir le même mot de passe pour accéder à Linux et pour accéder à un dossier Web) ou avec la commande "htpasswd" d'Apache.

	- > htpasswd -c /etc/apache/users Moi

Ici on crée le fichier /etc/apache/users et on ajoute un compte (Moi), il va nous demander d’écrire un mot de passe.
N'utiliser l'option "-c" que la première fois.

##3. Creation d’une page html avec une relation à une base de donnée.

Il faut tout d’abord créer une base de donnée pour ca il suffit d’écrire l’adresse de notre site dans un navigateur suivi de /phpmyadmin.

	- 51.255.40.54/phpmyadmin

On arrive sur une page qui nous guide dans la création d’une base de données. Pour créer une nouvelle base de données, entrez un nom dans le champ de formulaire prévu à cet effet et cliquer sur créer. Il suffit de suivre les étapes pour créer une petite base de données.

Pour afficher la base de données dans une page html il faut à nouveau se déplacer dans /var/www/b2b.wt10.ephec-ti.be/public_html/ sauf que ici le fichier sera index.php 

    - <?php
      - $base = mysqli_connect('127.0.0.1', 'root', 'coucou') or die ("Erreur de connexion");
      - $req = mysqli_query($base, "Select * from Test.testTable") or die ("Erreur de requête".mysqli_error($base));
      - mysqli_close($db);
    - ?>


