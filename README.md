# Le Vault — Plateforme d'apprentissage & suivi

Plateforme personnelle d'apprentissage et de suivi, bâtie sur le **plan de reconstruction cérébrale**.
Onze couloirs — six musique/audio (Acoustique, Sonorisation, DJ, MAO/Reaper, Piano, Chant),
trois carrière (Ingénierie mécanique, Carrière & négociation, Lecture technique), un
création littéraire (Recueil poétique, volet juridique et fiscal) et un projet doctoral
(Doctorat en autonomie, avec séparation stricte faits sourcés / extrapolations) — une
bibliothèque de 1080 exercices MIDI jouables et téléchargeables, un parcours de lecture de
24 livres, des antisèches imprimables, des formulaires DJ par client, une page Protocole,
et un espace enseignement.

Le site est **entièrement statique** : une fois les fichiers en ligne, il fonctionne tout seul,
sans serveur ni base de données. Toute ta progression est enregistrée dans ton navigateur.

---

## Mettre le site en ligne — sans aucune ligne de commande

Tout se fait à la souris, depuis le site de GitHub et celui de Cloudflare. Aucune installation,
aucun terminal. Compte deux dossiers dans le ZIP fourni :

- **`dist/`** — le site déjà construit, prêt à héberger. **C'est celui-ci qu'on met en ligne.**
- le reste (dossiers `src`, `scripts`, etc.) — le code source, utile seulement si tu veux
  modifier le site plus tard. Tu peux l'ignorer pour un simple déploiement.

### Étape 1 — Créer un compte et un dépôt GitHub

1. Va sur **github.com** et crée un compte (gratuit) si tu n'en as pas.
2. En haut à droite, clique sur le **+** puis **New repository**.
3. Donne-lui un nom, par exemple `le-vault`.
4. Laisse-le en **Public** (ou Private, les deux marchent avec Cloudflare).
5. Coche **Add a README file** (peu importe, on le remplacera).
6. Clique **Create repository**.

### Étape 2 — Envoyer les fichiers du site (glisser-déposer)

1. Sur la page de ton dépôt, clique sur **Add file** → **Upload files**.
2. Ouvre le dossier **`dist`** sur ton ordinateur.
3. Sélectionne **tout ce qu'il y a à l'intérieur** de `dist` (les fichiers *et* les
   sous-dossiers `assets`, `midi`, `notes`), puis **glisse-les** dans la zone d'upload
   de la page GitHub.
   > ⚠️ Glisse le **contenu** de `dist`, pas le dossier `dist` lui-même — il faut que
   > `index.html` se retrouve à la racine du dépôt.
   >
   > Le dossier `midi` contient beaucoup de fichiers : l'upload peut prendre quelques minutes.
   > Si ton navigateur peine, tu peux glisser les sous-dossiers en deux ou trois fois
   > (d'abord `index.html` + `assets` + `_headers` + `_redirects`, puis `midi`, puis `notes`).
4. En bas, laisse le message par défaut et clique **Commit changes**.

### Étape 3 — Publier avec Cloudflare Pages

1. Va sur **dash.cloudflare.com** et crée un compte gratuit.
2. Dans le menu de gauche : **Workers & Pages** → bouton **Create** → onglet **Pages**
   → **Connect to Git**.
3. Autorise Cloudflare à accéder à GitHub, puis choisis ton dépôt `le-vault`.
4. À l'écran de configuration, comme le site est **déjà construit**, laisse
   **Build command vide** et mets **Build output directory** sur `/` (la racine).
   *(Framework preset : « None ».)*
5. Clique **Save and Deploy**.

Au bout d'une minute, Cloudflare te donne une adresse du type
`https://le-vault.pages.dev` — ton site est en ligne. 🎉

À chaque fois que tu re-glisseras des fichiers mis à jour sur GitHub (Étape 2),
Cloudflare republiera tout seul.

---

## Mettre à jour un contenu plus tard (toujours sans commande)

Tout ce que tu vois à l'écran (progression, élèves, séances) vit dans ton navigateur :
rien à redéployer pour ça.

Pour changer un **texte, un exercice ou un formulaire**, il faut modifier le code source
et reconstruire le site — ça, ça demande soit un développeur, soit l'outil en ligne
**StackBlitz** (stackblitz.com), qui ouvre le projet dans le navigateur, permet de
l'éditer et de retélécharger un nouveau dossier `dist`, sans rien installer. Si tu veux,
je peux te préparer un guide pas-à-pas pour cette partie le moment venu.

---

## Ce que contient la plateforme

- **Tableau de bord** — les 7 principes du protocole, la semaine périodisée à cocher,
  le journal de séance avec métrique objective et courbe de tendance.
- **Couloirs** — les 11 domaines, leurs phases à cocher, et pour chacun des exercices
  guidés avec la métrique à mesurer.
- **Oreille** — 1080 exercices MIDI : écoute en un clic dans le navigateur *ou*
  téléchargement du fichier `.mid` pour Reaper. Tempo réglable, suivi de complétion.
- **Antisèches** — condensés de cours (sono, table de mixage, VideoPsalm, transitions DJ),
  imprimables pour la régie ou la transmission.
- **Formulaires DJ** — deux variantes (standard, cérémonie chrétienne), en-tête au nom
  du couple, impression A4 propre (l'interface disparaît à l'impression).
- **Enseignement** — bascule en haut à droite : ajoute des élèves, assigne des exercices,
  suis l'avancement. (Données locales pour l'instant ; conçu pour ouvrir aux comptes réels plus tard.)

---

## Bon à savoir

- **Le son démarre au premier clic** sur un bouton « Écouter » — c'est une règle normale
  des navigateurs, aucun réglage à faire.
- **Rien ne quitte l'appareil** : la progression est stockée localement. Sur un autre
  ordinateur ou navigateur, elle repart de zéro. Le bouton **Réinitialiser** (bas du
  tableau de bord) efface tout.
- Le site marche aussi bien sur ordinateur que sur mobile.

---

## Note d'honnêteté (protocole)

Aucune méthode ne « débloque » une capacité cérébrale latente ni n'augmente le QI général :
le transfert entre tâches est faible. Ce qui fonctionne est cumulatif — pratique profonde d'un
domaine, condition physique, sommeil, exposition graduée au stress, attention — et compose, sur
des années, la prise de décision experte par reconnaissance. Cette plateforme est un outil de
discipline et de mesure, pas un raccourci.


---

## ⚠️ Dépannage : « je ne vois pas la nouvelle version après redéploiement »

Le site en ligne montre encore l'ancienne version alors que vous avez remplacé les fichiers ?
C'est presque toujours l'une de ces deux causes. Faites-les dans l'ordre.

### 1. Vider le cache Cloudflare (cause n°1)

Cloudflare garde en cache l'ancienne page `index.html`, qui pointe vers l'ancien code.

1. Dashboard Cloudflare → votre projet Pages.
2. **Caching** → **Purge Everything** (ou « Purger tout »).
3. Rechargez le site avec un **rechargement forcé** : `Ctrl + Shift + R` (Windows/Linux)
   ou `Cmd + Shift + R` (Mac). Ou testez en **navigation privée**.

### 2. Supprimer les anciens fichiers `assets/` fantômes (spécifique à l'upload GitHub)

Chaque build crée un fichier au nom unique, ex. `index-_9-hfxta.js`. Quand vous glissez
le nouveau dossier `assets/` sur GitHub, l'upload **ajoute** le nouveau fichier à côté de
l'ancien sans supprimer ce dernier. Ce n'est pas bloquant en soi, mais ça encombre.
Pour repartir propre : sur GitHub, ouvrez le dossier `assets/`, supprimez les anciens
`index-*.js` et `index-*.css` qui ne correspondent pas à ceux du nouveau `dist/assets/`.

### Comment vérifier quelle version est réellement servie

Sur le site en ligne : clic droit → **Afficher le code source de la page**
(ou tapez `view-source:` devant l'adresse). Cherchez la ligne `<script ... src=...>`.
Le nom du fichier `.js` doit être **identique** à celui présent dans votre `dist/assets/`.
S'il diffère, c'est que l'ancien `index.html` est encore servi (→ videz le cache, étape 1).

---

## ✅ Méthode de déploiement recommandée : Direct Upload Cloudflare (un seul ZIP)

Plus fiable que le glisser-déposer fichier par fichier sur GitHub : Cloudflare remplace
**tout** le site d'un coup, aucun fichier fantôme possible.

1. Dashboard Cloudflare → **Workers & Pages** → **Create** → onglet **Pages**
   → **Upload assets** (et non « Connect to Git »).
2. Donnez un nom au projet.
3. Glissez directement le fichier **`le-vault-dist.zip`** (Cloudflare décompresse tout seul),
   ou glissez le **contenu** du dossier `dist`.
4. **Deploy**. À chaque mise à jour, revenez sur le projet → **Create new deployment**
   → glissez le nouveau ZIP. L'ancienne version est intégralement remplacée.

Avec cette méthode, GitHub devient optionnel (utile seulement pour versionner le code source).

---

## Nouveautés v2026-12-14-3

- **Cours lisibles dans le site** : menu « Cours » (28 documents) et bouton « Lire » dans l'onglet
  Documents de chaque couloir. Le .docx reste téléchargeable.
- **MAO** : curriculum complet, 42 semaines (avant : 1 seule semaine remplie, et S25-S42 absentes).
- **Poésie et Doctorat** : un dossier complet chacun (avant : aucun document).
- Chiffres revérifiés sur sources officielles le 14/12/2026 (frais de doctorat 2026-2027, taux
  et seuils des artistes-auteurs).
- Bloc « Aujourd'hui », menu mobile, semaine remise à zéro le lundi, import sécurisé, etc. :
  voir `CHANGELOG.md`.

### Mettre à jour un cours (pour un développeur)
Après avoir modifié ou ajouté un .docx dans `public/docs/` (et `src/data/documents.json`) :
```
pip install mammoth python-docx
python3 scripts/build_cours.py        # pages lisibles en ligne (public/cours/)
python3 scripts/extract_mao.py        # seulement si un document MAO a changé
python3 scripts/build_poesie_doc.py   # seulement si le contenu Poésie du site a changé
VITE_VAULT_VERSION=v2026-12-14-3 npm run build
```
