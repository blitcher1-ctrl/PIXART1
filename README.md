# PixArt

Devine le film derrière l'affiche pixelisée. L'affiche se précise petit à petit : plus tu trouves vite, plus tu marques de points.

- **4 choix** : trouve le bon titre parmi 4 propositions.
- **Expert** : tape le titre toi-même (titre français ou original, petites fautes acceptées). Chaque erreur rend l'image plus nette et te coûte des points.
- Partie de 5, 10 ou 20 affiches, bonus de série, meilleur score enregistré sur l'appareil.

Le jeu tient dans un seul fichier `index.html`, sans serveur. Les affiches sont chargées depuis Wikipédia pendant la partie, donc il faut une connexion internet.

## Mettre le site en ligne (GitHub Pages)

1. Sur GitHub, ouvre le dépôt → **Settings** → **Pages**.
2. Dans **Source**, choisis **Deploy from a branch**.
3. Branche **main**, dossier **/ (root)**, puis **Save**.
4. Au bout d'une minute, le jeu est disponible sur `https://<ton-pseudo>.github.io/PIXART1/`.

Sur téléphone, ouvre ce lien puis **Ajouter à l'écran d'accueil** pour l'avoir comme une appli.

## Ajouter des films

Dans `index.html`, la liste `FILMS` contient une ligne par film :

```js
{t:"Titre français", w:"Titre de l'article Wikipédia anglais", y:1999, a:["autre titre accepté"]},
```

`w` sert à trouver l'affiche sur Wikipédia (le titre exact de la page en anglais, par exemple `Jaws (film)`).

## Tester sur ton ordinateur

Ouvre simplement `index.html` dans un navigateur, ou lance un petit serveur dans le dossier :

```
npx serve .
```
