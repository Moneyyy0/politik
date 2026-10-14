# Hémicycle

Un site pour comprendre la politique avant les prochaines élections, avec une interface inspirée des menus de jeux de stratégie.

Première page : l'hémicycle de l'Assemblée nationale, groupe par groupe, de la gauche à la droite (couleurs plus sombres aux extrémités), avec des logos pour le groupe du Président de la République et celui du chef du gouvernement.

Site statique : HTML, CSS et JavaScript, sans outil de build.

## Structure

```
index.html      page d'accueil
css/style.css   mise en forme
js/data.js      groupes, effectifs, couleurs, texte des infobulles (à modifier ici)
js/app.js       dessin de l'hémicycle et interactions
```

## Voir le site en local

Ouvrir `index.html` dans un navigateur, ou lancer un petit serveur :

```
python3 -m http.server 8000
```

## Mettre à jour les effectifs

Les chiffres viennent de la page « Effectif des groupes politiques » de l'Assemblée nationale :
https://www2.assemblee-nationale.fr/instances/liste/groupes_politiques/effectif

Modifier `seats` pour chaque groupe dans `js/data.js`, puis `META.date` et `META.vacant`. Le total des sièges dessinés (groupes + non-inscrits) plus les sièges vacants doit faire 577.

## Publier sur GitHub Pages

1. Créer un dépôt sur GitHub et y envoyer ces fichiers.
2. Dans le dépôt : Settings → Pages → « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Le site est disponible à `https://<utilisateur>.github.io/<dépôt>/`.

## Idées pour la suite

- Fiche détaillée d'un groupe au clic (programme, histoire, personnalités).
- Sections Partis, Élections et Lexique (déjà annoncées dans le menu).
