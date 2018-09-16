# Configurer un poste développeur

## Système d'exploitation
L'OS utilisé pour le développement doit être du type **Debian 8** (Jessie). Ceci inclus les versions dérivée de Jessie, telle que : 
 * Ubuntu (version 16.04, Xenial)
 * Mint (version 18, Sylvia)
 * PureOS (version 8, Prometheus)
 * ...

## Librairies spécifiques

### Gestionnaire de version : Git

Installation classique : 
`$ sudo apt install git`

### Serveur : Node
NodeJS dans sa version 8.X doit être installé en premier lieu. Pour Xenial :
`$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -`
`$ sudo apt-get install -y nodejs`

Vérifier la version avec `node -v`

**Important** : ne pas installer depuis le dépôt standard qui propose un paquet node non à jour.

### Base de donnée : MongoDB

Il est nécessaire de disposer d'une version 3.6.X de MongoDB. Pour les distributions basée sur Ubuntu, importer tout d'abord la clef GPG :

`$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5`
Ajoutez ensuite le package mongoDB multiverse ubuntu à la liste des sources : 

`$ echo "deb [ arch=amd64,arm64 ] http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" \`
`| sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list`

Recharger la liste des paquets

`$ sudo apt update`

Enfin, installer mongodb :

`$ sudo apt-get install -y mongodb-org`

Pour tester l'installation de mongodb, lancer le démon 
`$ sudo service mongod start`
Puis lancer la ligne de commande mongo
`$ mongo`

### Process manager : PM2

Vous aurez aussi besoin du gestionnaire de processus PM2, l'installation est plus simple
`$ npm install pm2@latest -g`

Tester avec la commande `pm2`

### Gestionnaire de paquet javascript : Bower

Les composants Polymer 1 sont distribués via Bower. Ce dernier est requis pour installer MOGGLE et ses dépendances. Bower est malheureusement *deprecated*, des warnings seront affichés durant son installation.

Pour Ubuntu, l'installation de Bower nécessite la directive `--unsafe-perm`

`$ npm install bower -g --unsafe-perm`

### Outil CLI pour Polymer

Polymer propose un outil en ligne de commande qui facilite beaucoup le développement et le test de composants. Pour pouvoir utiliser les composants Polymer 1, il est nécessaire d'installer la version 1.1.0 (maximum) de l'outil.

`$ npm install polymer-cli@1.0.0 -g --unsafe-perm`

Tester l'installation avec :

`$ polymer`