# Qu'est-ce donc que Munin ?

Demandons à [Wikipédia](http://fr.wikipedia.org/wiki/Hugin_et_Munin) :

> Dans la mythologie nordique, Hugin (du vieux norrois huginn signifiant « pensée » ou « esprit ») et Munin (du vieux norrois muninn signifiant « mémoire ») sont les deux corbeaux messagers qui accompagnent Odin. À l'aube, ils partent et parcourent les neuf mondes et reviennent le lendemain matin pour rapporter au dieu ce qu'ils ont vu et entendu, en le lui murmurant à l'oreille.

Hmmm... quelque chose me dit que ce n'est pas tout à fait à ce Munin-ci que l'on faisait allusion...

Il existe [une autre page Wikipedia](http://fr.wikipedia.org/wiki/Munin_(logiciel)) :

> Munin est un outil de surveillance système et réseau open source sous licence publique générale GNU1. Il s'appuie sur l'outil RRDTool.

# Où trouve-t-on ce serveur Munin ?

Le serveur est prêté par SpaceFox. Ceci évite d'avoir un serveur sur la prod ou la préprod, qui tomberait en même temps que cet environnement - ce qui n'est pas _très_ intéressant...

* Adresse : http://sd-41281.dedibox.fr/munin/
* Login : zds
* Mot de passe : demande par MP
* Le serveur n'est pas dédié à ZdS, vous pouvez aller regarder les autres stats mais elles n'ont pas grand intérêt je pense...

# Installation de Munin sur le serveur

Munin fonctionne avec un serveur (qui récolte les données et trace les graphes) et une série de nœuds (les serveurs monitorés, qui se contentent de fournir les données à la demande).

La connexion se fait via un tunnel SSH, pour éviter les problèmes d'ouvertures de port.

## Installation du noeud

Sous root :

```
apt-get install munin-node libcache-cache-perl
```
munin-node est le nœud Munin, libcache-cache-perl est une bibliothèque indispensable pour monitorer MySQL.

## Configuration du noeud

Par défaut, le nœud aura le nom défini comme hostname dans la machine. On peut le changer dans le fichier /etc/munin/munin-node.conf grâce à la directive host_name (spécifique à Munin).
Si le fichier de configuration du nœud a été modifié, il faut redémarrer le service pour que les changements soient pris en compte : `service munin-node restart`