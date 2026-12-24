# ARCANA — version commerciale

Site vitrine statique gratuit, conçu pour GitHub Pages et les téléphones.

## Fichiers
- `index.html` : contenu du site
- `style.css` : design responsive
- `script.js` : année automatique dans le pied de page
- `images/` : déposer les deux couvertures

## Couvertures à ajouter
- `images/couverture-oracle.jpg`
- `images/couverture-maitre.jpg`

Les images peuvent être en JPG ou PNG, mais si elles sont en PNG, renommer les fichiers en `.jpg` ne suffit pas : il faut aussi modifier les extensions dans `index.html`.

## Liens Amazon
Dans `index.html`, rechercher les deux liens `https://www.amazon.fr/` dans la section « Retrouvez les romans sur Amazon » et remplacer chaque adresse par le lien exact de la fiche du livre.

## Publication gratuite
Dans GitHub, ouvrir le dépôt `arcana-zoltar`, choisir Add file > Upload files, puis envoyer `index.html`, `style.css`, `script.js`, `README.md` et le dossier `images` avec les couvertures. Valider avec Commit changes.
Pour activer le site : Settings > Pages > Deploy from a branch > main > /(root) > Save.
