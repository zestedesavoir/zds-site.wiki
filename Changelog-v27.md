## Mise en production
### Avant de mettre à jour ZDS

Suivre les instructions pour installer le serveur zmarkdown : https://gist.github.com/vhf/161206d6fb1d158b09e366561cef02e3

### Après avoir lancé le script d'upgrade mais avant de redémarrer le service zds
- installez nodejs https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions
- assurez-vous que la variable `$HOME` existe et possède une valeur cohérente
- `npm install -g yarn pm2`
- dans le repo : 
```
cd zmd
yarn install
pm2 start
cd ..
./scripts/install_resources.sh
./scripts/install_fonts.sh
```
`ZMD_V=5.1.0`
------------

### Changements dans le systemd

#### Le watchdog
changer le fichier `/etc/systemd/system/zds-watchdog.service` en
```
[Unit]
Description=Zeste de Savoir - Watchdog
After=network.target

[Service]
User=zds
Group=zds
Environment=ZDS_CONFIG=/opt/zds/config.toml
Environment=DJANGO_SETTINGS_MODULE=zds.settings.prod
#WorkingDirectory=/opt/zds/zdsenv/zds-site
WorkingDirectory=/opt/zds/app
ExecStart=/opt/zds/zdsenv/bin/python /opt/zds/app/manage.py publication_watchdog
ExecStop=/bin/kill -s TERM $MAINPID

[Install]
WantedBy=multi-user.target
```


## Fonctionnalités à tester en bêta

- tout ce qui nécessite du markdown
    - les forums (vérifier que ça fonctionne et que le design n'est pas cassé aussi bien avec des nouveaux messages qu'avec des anciens qu'on modifie)
    - les contenus (idem)
- les PDF (nouveauté)
- les epubs (nouveauté)
- publication partielle (nouveauté)