# Kit images LinkedIn Beez TI

Images 1200×1200 px pour la page LinkedIn Beez TI, créées par l'agent LinkedIn.

## Marche à suivre
1. Écrire un fichier HTML autonome (1200×1200) dans `kit/travail/`, en s'inspirant de `kit/exemples/`.
2. Rendre : `python3 kit/render.py /chemin/absolu/fichier.html /chemin/absolu/images/AAAA-MM-JJ-sujet.png`
   (Chrome : `/usr/bin/google-chrome` ; sinon installer Playwright + Chromium et retirer `executable_path`).
3. Regarder le PNG avant de le publier, corriger si un texte dépasse ou manque de contraste.
4. `git add images && git commit && git push`, puis utiliser
   `https://raw.githubusercontent.com/jimteckfx/beez-linkedin/main/images/<fichier>.png` dans Buffer.

## Identité
- Jaune Beez #FFCB05, noir #141414, blanc. Polices : Poppins (titres, 700-800), Inter (texte).
- Logo : `logos/logo-texte-noir.png` (sur fond clair, ajouter `filter:brightness(0)` sur fond jaune pour que l'abeille ressorte), `logos/logo-texte-blanc.png` (sur fond foncé), `logos/abeille-jaune.png` (abeille seule, en grand filigrane possible).
- Le logo Beez TI apparaît sur chaque image.

## Styles à faire varier selon le post
- Fond jaune, gros titre noir (voir exemple).
- Fond noir, titre blanc avec un mot en jaune.
- Fond blanc ou crème, accents jaunes et noirs.
- Avant / après en deux cartes (Sans gestion / Avec Beez TI).
- Une grosse question ou citation du quotidien (« C'est quoi le mot de passe du Wi-Fi ? »).
- Une scène simple dessinée en formes (écran, cellulaire, porte, horloge « 8 h ») en SVG.
Jamais deux images de suite dans le même style.

## Règles
- Titre de 3 à 8 mots, du quotidien, jamais technique. Lisible sur un cellulaire.
- Peu de texte : titre + au plus 6 courtes lignes.
- Aucun logo d'Apple, d'Ubiquiti ou d'une autre marque, aucune photo de personne réelle.
- Contraste fort (texte foncé sur jaune, ou blanc/jaune sur noir).
