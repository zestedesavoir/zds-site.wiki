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

## Configuration générale du noeud

Par défaut, le nœud aura le nom défini comme hostname dans la machine. On peut le changer dans le fichier /etc/munin/munin-node.conf grâce à la directive host_name (spécifique à Munin).
Si le fichier de configuration du nœud a été modifié, redémarrer le service pour que les changements soient pris en compte : `service munin-node restart`.

**Attention !** Comme les données sont récupérées toutes les 5 minutes et qu'il faut en général 2 données pour avoir un affichage pas déconnant, **il faut attendre 10 minutes pour être sûr d'avoir les changements sur le serveur**. Des _vraies_ minutes avec toutes les secondes dedans...

Par défaut l'utilisateur n"a pas de shell configuré. On lui en ajoute un : `chsh -s /bin/sh munin`

Se connecter à l'utilisateur munin : `su - munin`

Ajouter la clé du serveur dans le fichier d’autorisations SSH de l’utilisateur munin du serveur : `~./ssh/authorized_keys`

La clé publique du serveur Munin utilisé est :
 
```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCy+mHVvPg9ab/4V/pO/R5GqIPpJ/cLAn0s5J9Ji1HSyXq1A4Th+m8dTIwz0JdEzY2bgwWSfBQEcbkjKpi2/Iq0eKZIDS8sLK8kpKf0rKr930FU5eI+cB1FXRAs+yuNwAt30VjaRKee+0YUVUeovbpA67yq4vuIY3sOjXAgVlfk/Ut0q0dK0WIaQKYrp5MIhIhGR4LWLatvE4TAMsHdUQm3LD+/YoeCYfD5br0b6wEDyth2mNpQgh3rxxp2zMiyQeZ/k47li3W5tDp+jYWb2SwvrNaTVzr6SREvlyqmxPmILsXGdNC6ywVDYLsVGHjl4cOIcWg7KnQXDdH9LPjU/s5V munin@sd-41281
```

Depuis le serveur Munin, vérifier que l’on peut se connecter sur le nœud en SSH : `ssh munin@{adresse_du_noeud}`

C'est tout. Pas d"ouverture de ports ni d’autorisations d’IP distantes à paramétrer : toute la connexion est gérée par SSH. Du point de vue du nœud Munin, le serveur est local.

Il faut aussi ajouter le nœud à la liste côté serveur.

## Configuration des plugins par défaut

Les plugins suggérés sont visibles avec `munin-node-configure --suggest`

Munin fournit les commandes à lancer pour activer ces plugins avec `munin-node-configure --suggest --shell`.

## Le cas de MySQL

Munin pour MySQL nécessite `libcache-cache-perl`. Ceci installé, les commandes sont dans le _suggest_.

Astuce : le plugin envoie une erreur critique quand InnoDB a moins de 2 Go de tablespace libre... sauf que la configuration par défaut est de 10 Mo en auto-increment !

Le mieux est de désactiver cette alerte ; pour ce faire il suffit de créer un fichier de configuration /etc/munin/plugin-conf.d/mysql_innodb.conf :

```
[mysql_innodb]
env.warning 0
env.critical 0
```

## Monitorer nginx

Pour que nginx soit monitoré, il doit exposer ses statistiques. Pour ce faire, créer un fichier  /etc/nginx/sites-available/status qui contient :

```
server {
        server_name localhost;
        access_log off;
        location /nginx_status {
                stub_status on;    # activate stub_status module
                access_log off;
                allow 127.0.0.1;   # restrict access to local only
                deny all;
        }
}
```

Activer ce site, recharger la conf nginx, activer la surveillance nginx comme indiqué dans les suggestion Munin, redémarrer le noeud Munin.

## Surveillance de Django lui-même

Test de https://github.com/ccnmtl/django-munin