# Images du jour

Le « studio » (session Claude avec accès en écriture) dépose ici, avant 6 h 35 les lundis et mercredis :
- `images/AAAA-MM-JJ-sujet.png` : l'image sur mesure du post du jour ;
- `a-publier/AAAA-MM-JJ.json` : la fiche qui l'accompagne.

Format de la fiche :
```json
{
  "date": "AAAA-MM-JJ",
  "type": "Solution | Actualité",
  "sujet": "situation ou nouvelle en une phrase",
  "titre_image": "titre affiché sur l'image",
  "image_url": "https://raw.githubusercontent.com/jimteckfx/beez-linkedin/main/images/....png",
  "angle": "l'angle du post en 1-2 phrases",
  "sources": ["liens vérifiés si Actualité"]
}
```
L'agent LinkedIn lit la fiche du jour, écrit le texte qui va avec l'image et publie.
