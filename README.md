# Tri Photo

Ouvrir index.html dans Chrome ou Edge. Aucun serveur, compte ou téléchargement de modèle. Cliquer sur « Essayer sur 4 exemples » pour découvrir les résultats. Les carrés de couleur sont des illustrations synthétiques.

1. Facultatif : déplier « Personnaliser les noms des catégories » et saisir un intitulé en face de chaque teinte utile.
2. Sélectionner les clichés ensemble (Ctrl + clic). Chaque nouvelle sélection remplace la précédente.
3. Examiner les photos à vérifier, puis exporter le CSV avant de fermer la page. Les réglages ne sont pas conservés. Le CSV contient les noms de fichiers, jamais les images. Les originaux ne sont ni déplacés ni modifiés.

## Interprétation

Une ligne par photo. L'application réduit le grand côté à 640 pixels maximum et classe les pixels par teinte HSV en huit familles. Elle ignore les pixels transparents ou peu opaques, très sombres ou peu saturés. Au moins 1 % des pixels et au minimum 10 pixels doivent rester. Une famille doit représenter au moins 65 % des pixels retenus. Sinon la photo est à vérifier. Les pourcentages décrivent les pixels colorés, pas des probabilités ou des proportions de bactéries.

Ces seuils sont provisoires. Les fonds colorés, inscriptions, reflets, variations d'éclairage et teintes proches des frontières peuvent fausser le tri. Le logiciel ne distingue pas les objets individuels et ne reconnaît aucune espèce. Aucune validation biologique ou clinique. Vérifier les résultats sur des photos représentatives déjà classées avant utilisation.

## Développement

Tout le code tient dans index.html. Tests facultatifs avec Node.js : node test.js. Les tests portent sur les couleurs synthétiques et la protection des cellules CSV. Licence MIT. Ne pas publier de photos ni de résultats dans le dépôt.
