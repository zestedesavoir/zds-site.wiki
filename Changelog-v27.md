## Mise en production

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

## Fonctionnalités à tester en bêta

- tout ce qui nécessite du markdown
    - les forums (vérifier que ça fonctionne et que le design n'est pas cassé aussi bien avec des nouveaux messages qu'avec des anciens qu'on modifie)
    - les contenus (idem)
- les PDF (nouveauté)
- les epubs (nouveauté)
- publication partielle (nouveauté)