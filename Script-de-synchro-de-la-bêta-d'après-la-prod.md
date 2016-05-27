J'ai fais un script de synchro de la bêta depuis la prod. Il se lance **depuis la prod** (pour des questions de droits) et est appelé `sync_beta.sh` dans la home de `zds`.

Voici le code, au cas où :

```bash
#!/bin/bash

ZDS_ENV_PATH_PROD="/opt/zds/zdsenv/"
ZDS_ENV_PATH_BETA="/opt/zdsenv/"

read -p "ATTENTION ! Ceci va supprimer TOUS LES TESTS faits sur la bêta et l'aligner avec la prod. Voulez-vous continuer ? [oui/NON] (en toutes lettres) " REPLY
if [[ ! $REPLY = "oui" ]]
then
    echo "OK, au revoir."
    exit 1
fi
read -p "Arrêtez ZdS sur la bêta (sudo systemctl stop nginx.service) et appuyez sur une <entrée> pour continuer" -r

echo "========== Dump de la base de données… =========="
DUMP="/tmp/dump_prod_`date -I`.sql"
echo "Mot de passe du compte root de la BDD de prod :"
mysqldump -u root -p -B zdsdb --add-drop-database > ${DUMP}
echo "Transfert de la base de donnése…"
rsync -avz --progress ${DUMP} beta.zestedesavoir.com:${DUMP}
rm ${DUMP}

echo "========== Synchronisation du contenu public… =========="
rsync -av --delete-after --progress ${ZDS_ENV_PATH_PROD}ZesteDeSavoir/contents-public/ beta.zestedesavoir.com:${ZDS_ENV_PATH_BETA}ZesteDeSavoir/contents-public

echo "========== Synchronisation du contenu privé… =========="
rsync -av --delete-after --progress ${ZDS_ENV_PATH_PROD}ZesteDeSavoir/contents-private/ beta.zestedesavoir.com:${ZDS_ENV_PATH_BETA}ZesteDeSavoir/contents-private

echo "========== Synchronisation des médias… =========="
rsync -av --delete-after --progress ${ZDS_ENV_PATH_PROD}ZesteDeSavoir/media/ beta.zestedesavoir.com:${ZDS_ENV_PATH_BETA}ZesteDeSavoir/media

echo "========== Finalisation =========="
echo "SUR LE SERVEUR DE BÊTA, compte zds :"
echo "1. Importer la BDD : mysql -u root -p -B zdsdb < ${DUMP}"
echo "2. Supprimer le fichier de dump : rm ${DUMP}"
echo "3. Redémarrer ZdS : sudo systemctl start nginx.service"
echo "4. (Re)-déployer ZdS, ne serait-ce que pour passer les migrations : ./update_and_deploy.sh <tag name>"
```