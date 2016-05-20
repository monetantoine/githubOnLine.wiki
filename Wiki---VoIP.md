#Ici nous allons détaillés  comment nous avons mis en œuvre le système de téléphonie IP dans notre réseau.

##1)Tout d’abord notre container :

                      - docker run --name=Voip				      //nom du container
                      - --volume=/home/github/Voip:/etc/asterisk              //volume partager
                      - --publish=5060:5060/udp                               // port sip
                      - -ti                                                   // pour un accès direct
                       Ubuntu                                                 //Notre image de base

##2)Installation:

###Ici on va installer Asterisk en compilant ses sources pour avoir à disposition la dernière version :

      - apt-get update && apt-get upgrade
      - apt-get install build-essential libxml2-dev libncurses5-dev linux-headers-`uname -r` libsqlite3-dev libssl-dev

###Création du fichier contenant nos ressources :

       - mkdir /usr/src/asterisk
       - cd /usr/src/asterisk

###Telecharger la derniere version:

      - wget http://downloads.asterisk.org/pub/telephony/asterisk/releases/asterisk-10.7.0.tar.gz
      - tar xvzf asterisk-10.7.0.tar.gz
      - cd asterik-asterisk-10.7.0
      - ./configure

###On termine l’installation et on démarre le service :
      
      - make
      - make install
      - make samples
      - make config

      - /etc/init.d/asterisk start

###A chaque modification on reload en console Asterisk :µ

      - asterisk –cvvvvvvvvvvr
      - >reload
      - >exit

###Création des utilisateurs :

      - nano /etc/asterisk/users.conf

###Ici c’est la mise en commun des différents contextes 

      - [template](!)
      - type=friend
      - host=dynamic
      - dtmfmode=rfc2833
      - disallow=all
      - allow=ulaw

###Ici on crée notre premier utilisateur

      - [6001](template)                     //son numéro 
      - fullname = compt1 user1              //son nom
      - username =compt1:1                   //son surnom
      - secret=secret_compt1_user1           //son mot de passe
      - context = compt1                     //sa zone

###Ici on crée le deuxième

      - [6001](template) 
      - fullname = compt2 user1
      - username = compt2:1
      - secret=secret_compt2_user1
      - context = compt2


##Configuration du Diplan :

Nous sommes ici dans le fichier extensions.conf. En fonction du contexte on va créer l’ensemble des numéros qu’ils (personnes d’un contexte) peuvent joindre.

      - [compt1]
      - exten => _6XXX,1,Dial(SIP/${EXTEN},20)  //peut joindre les numéros de 6000 à 6999.
      - exten => _6XXX,2,Hangup() //Apres 20 seconde sans réponse on raccroche.

      - [compt2]
      - exten => _6XXX,1,Dial(SIP/${EXTEN},20)
      - exten => _6XXX,2,Hangup()

Il reste plus qu’à nous connecter depuis X-lite sur Windows ou CSip Simple depuis Android.

      - Nom du compte : compt1_user1
      - Utilisateur : 6001
      - Serveur : votre serveur
      - Mot de passe : secret_compt1_user1
