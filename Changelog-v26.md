## Mise en production
- Mettre à jour les fichiers de traduction pour les instances les utilisant.
- Avant de lancer la mise en prod :
    - supprimez le virtualenv
    - créez un nouveau virtualenv avec python3
    - n'oubliez pas de faire les bons liens vers les data/assets
    - installez libmysqlclient-dev (`sudo apt install libmysqlclient-dev`)
- Via l'admin Django, lier les casquettes `Staff`, `Communication`, `Conseil d'Administration` et `Équipe technique` au groupe leur correspondant.
- Via l'admin Django, marquer comme `is_staff` les casquettes `Staff`, `Équipe technique`, `Communication`, `Conseil d'Administration`, `DTC`, `Presse-Agrume`, `Maintainer` et `Release Manager`.

## Fonctionnalités à tester en bêta

- Fonctionnement des casquettes liées à des groupes
- Fonctionnement global des tutoriels (notamment l'historique), en prenant soin de mettre des contenus avec des caractères spéciaux et autre dans les messages de commit.
- Liste des casquettes
- L'admin Django
- Les corrections typographiques ayant été apportées