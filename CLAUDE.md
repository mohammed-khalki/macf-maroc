# MACF Maroc

Ressource indépendante et gratuite, en français, qui aide les entreprises marocaines à comprendre le Mécanisme d'ajustement carbone aux frontières de l'UE (MACF / CBAM) et à estimer son coût sur leurs exportations vers l'Europe, de 2026 à 2034.

## Contenu du site

Tout est dans `index.html`, organisé en sections (chacune précédée de son propre bloc `<style>`) :

| Ancre | Contenu |
|---|---|
| `#simulateur` | Simulateur : produit, méthode (émissions réelles / valeurs par défaut UE), volume, intensité, benchmark, prix du certificat, EUR/MAD, prix carbone marocain, curseur de décarbonation. Résultat en MDH, KPI, trajectoire 2026–2034, calcul pas à pas. |
| `#comprendre` | Principe du MACF, parcours en 5 étapes, formule. |
| `#secteurs` | Les six secteurs couverts et leur exposition au Maroc. |
| `#calendrier` | Frise des quotas gratuits (2026–2034) et dates clés. |
| `#agir` | Cinq actions pour un exportateur. |
| `#faq` | Questions fréquentes. |
| `#auteur` | À propos (auteur avec lien LinkedIn ; pas d'adresse e-mail publiée). |
| `footer` | Sources réglementaires et avertissement. |

Le JavaScript (en bas de page, dans un bloc `{ … }`) contient les données clés :
- `FA` : part de quotas gratuits restante par année (2026 → 2034) ;
- `MU` : majoration des valeurs par défaut (10 % en 2026, 20 % en 2027, 30 % ensuite) ;
- `P` : produits préremplis (volume, intensités réelle/défaut, benchmarks, prix export) ;
- `calc()` / `render()` : calcul et affichage.

Toute donnée réglementaire modifiée dans `FA`, `MU` ou `P` doit aussi être reflétée dans les textes concernés (calendrier, FAQ, indications du simulateur) et dans la date « mises à jour en … » du pied de page.

## Règles

### 1. Un seul fichier HTML
- Le site reste un unique fichier `index.html` : CSS et JavaScript en ligne, aucun fichier `.css`, `.js` ni image séparé, aucune étape de build, aucun framework ni bibliothèque.
- Seule dépendance externe tolérée : la police Libre Franklin (Google Fonts), avec `system-ui, sans-serif` en repli. N'en ajouter aucune autre.
- Garder la convention actuelle : un bloc `<style>` juste avant la section qu'il met en forme.

### 2. Sources officielles uniquement
- Chiffres, dates, seuils, taux et règles proviennent uniquement de sources officielles : Commission européenne (taxation-customs.ec.europa.eu), EUR-Lex (règlements et règlements d'exécution), Parlement européen et Conseil de l'UE, et, côté Maroc, les sites gouvernementaux et institutionnels officiels.
- Pas de blogs, cabinets de conseil, médias ni contenus générés comme source d'un fait réglementaire.
- Toute nouvelle source utilisée est citée dans le pied de page, avec la référence du texte (ex. « Règlement (UE) 2023/956 ») et un lien direct.
- Si un fait ne peut pas être vérifié sur une source officielle, ne pas l'ajouter : le signaler à l'utilisateur.
- Les valeurs préremplies du simulateur restent présentées comme des ordres de grandeur indicatifs ; l'avertissement du pied de page ne doit pas être retiré.

### 3. Palette : bleu, vert, blanc, noir
Utiliser exclusivement les variables CSS définies dans `:root`, jamais de couleur codée en dur dans une section :

| Variable | Rôle | Clair | Sombre |
|---|---|---|---|
| `--bg` | fond (blanc) | `#ffffff` | `#0e1621` |
| `--ink` | texte (noir) | `#0f1720` | `#e8eef5` |
| `--blue` | bleu principal (liens, accents) | `#1d5fbf` | `#5b9cf0` |
| `--navy` | bleu nuit (chiffres clés, mise en avant) | `#0a2a5e` | `#9fc2ff` |
| `--green` | vert (actions, opportunités) | `#13865b` | `#3fc495` |
| `--mut`, `--rule`, `--panel` | gris neutres de texte secondaire, filets, fonds de panneau | | |

- Aucune autre teinte (pas de rouge, orange, violet, jaune…), y compris pour les alertes.
- Les gris neutres dérivés du noir et du blanc sont admis ; une nouvelle nuance de bleu ou de vert ne s'ajoute que comme variable dans `:root`, avec ses valeurs claire et sombre.
- Conserver le mode sombre (`light-dark()`) et un contraste lisible dans les deux modes.

### 4. Lisible sur téléphone
Toute modification doit garder le site lisible et utilisable sur un écran de 360 px de large :
- pas de défilement horizontal de la page (les tableaux larges vont dans un conteneur `.scroll`) ;
- les grilles passent à une colonne via `@media` (points de rupture existants : 560, 600, 700, 760, 800, 860, 900 px) ; toute nouvelle grille prévoit son empilement ;
- zones tactiles d'au moins 44 px de haut, champs de saisie à 16 px minimum (évite le zoom automatique sur iOS) ;
- tailles de texte fluides avec `clamp()` pour les titres et grands chiffres ;
- conserver la balise `meta viewport`, `min-width:0` sur les éléments et le respect de `prefers-reduced-motion`.

Avant de considérer une modification terminée, vérifier le rendu à une largeur de téléphone (375 px) et sur ordinateur.

## Validation
- Tout changement de chiffre réglementaire ou de texte de section :
  proposer d'abord, appliquer après mon accord.
- Ne jamais publier (commit / push) sans ma validation explicite.

## Publication
- Site publié sur GitHub Pages depuis la branche main ;
  index.html reste à la racine du dépôt.

## Style rédactionnel
Français, ton d'expert neutre et sobre, phrases courtes. Montants en dirhams (DH, MDH) avec équivalent en euros, nombres au format français (`toLocaleString('fr-FR')`).
