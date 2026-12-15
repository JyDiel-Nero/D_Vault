# Journal des versions — Le Vault

## v2026-12-14-3 — Les cours, complets et lisibles dans le site
Construite depuis le **code source** (dossier `plateforme`), plus récent que le site en ligne : elle ajoute donc aussi le couloir **Doctorat en autonomie** (11 couloirs au lieu de 10). Les corrections des versions -1 et -2 y sont reportées.
- **Cours lisibles en ligne** : nouveau menu « Cours » avec les 28 documents, classés par couloir. Chaque cours a un sommaire cliquable et peut être imprimé ou téléchargé. Dans chaque couloir, l'onglet Documents a un bouton « Lire ».
- **MAO, curriculum complet** : 42 semaines et 499 tâches, extraites de tes deux documents MAO. Avant, 23 semaines sur 24 étaient vides et les semaines 25 à 42 n'existaient pas. Les coches déjà faites en semaine 1 sont conservées.
- **Doctorat** : ton dossier complet est ajouté, lisible et téléchargeable. Les frais ont été mis à jour pour 2026-2027 : 398 € de droits (265 € au taux réduit) et 105 € de CVEC, soit environ 503 € par an (source : Service-Public.fr, page vérifiée le 20 août 2026).
- **Poésie** : un dossier complet assemblé uniquement à partir du contenu déjà présent dans le site (curriculum et 3 antisèches), sans texte nouveau.
- **Chiffres corrigés** après vérification sur les sources officielles (le 14 décembre 2026) :
  - cotisations des artistes-auteurs : 17,35 % (et non « environ 16,20 % »), selon la Sécurité sociale des artistes-auteurs ;
  - droits sociaux complets à partir de 600 × Smic horaire, soit 7 212 € en 2026 (et non « 900 × Smic ») ;
  - micro-BNC : 83 600 €, seuil fixé pour 2026 à 2028 (BOFiP) ;
  - franchise de TVA : 50 000 €, avec une tolérance à 55 000 € (Service-Public.fr) ;
  - confirmés sans changement : TVA de 5,5 % sur le livre et 2,1 % en Corse (BOFiP), déclaration en ligne obligatoire depuis le 1er janvier 2026 (justice.fr).
- Nouveaux scripts reproductibles : `scripts/build_cours.py`, `scripts/extract_mao.py` et `scripts/build_poesie_doc.py`.

## v2026-12-14-2 — Le quotidien d'abord
- **Bloc « Aujourd'hui »** en tête du tableau de bord : le programme du jour (couloirs + fondamentaux, synchronisés avec la semaine), le **prochain exercice d'oreille** avec un bouton « Reprendre », et l'état de la **sauvegarde** (signalé après 7 jours sans sauvegarde).
- Oreille : le groupe et la page sont mémorisés ; « Reprendre » ouvre directement l'exercice et le met en évidence.
- Sauvegarde : fichier daté (`vault-sauvegarde-AAAA-MM-JJ.json`) et date de dernière sauvegarde retenue.

## v2026-12-14-1 — Corrections
- **Menu absent sur téléphone et tablette** (masqué sous 820 px sans remplacement) : menu défilant sous le logo.
- **89 fichiers MIDI de « Transcription » manquants** (jours 2 à 90) : le bouton « ↓ .mid » téléchargeait une page web. Fichiers générés depuis `notes/transcription.json`, au même format que le jour 1 (reproduit à l'octet près). Les 1080 MIDI annoncés existent désormais.
- **Importer un mauvais fichier effaçait toute la progression** : l'import refuse maintenant tout fichier qui n'est pas une sauvegarde du Vault.
- **Semaine périodisée jamais remise à zéro** (et « Adhérence 7j » faussée) : remise à zéro chaque lundi, score de la semaine passée conservé (`weekLog`). Les coches en cours sont gardées lors de la mise à jour.
- Courbe de tendance : les séances sans score ne comptent plus pour 0.
- Couloirs personnels : sélectionnables dans le journal, comptés dans la progression globale.
- Export CSV lisible par Excel en français (séparateur `;`, accents), avec le nom du couloir.
- Téléchargements fiables sous Firefox et Safari ; même fichier réimportable deux fois.
- Confirmation avant de supprimer une séance ou un élève ; la réinitialisation rappelle de sauvegarder.
- Alerte si le navigateur refuse d'enregistrer (stockage plein, navigation privée) au lieu d'une perte silencieuse.
- Page « introuvable » au lieu d'une page vide ; titre d'onglet propre à chaque page ; retour en haut à chaque changement de page ; Échap ferme les fenêtres ; liens directs `/oreille`, `/couloirs`… redirigés vers la bonne page.
- Marges : l'en-tête de page touchait le bord de l'écran sur mobile et était décalé sur ordinateur.
- Accessibilité : focus clavier visible, libellés des coches d'oreille et des pastilles de couleur.
- Nettoyage : 2 fichiers morts retirés de `assets/` (≈ 390 Ko). Description et README à jour (10 couloirs, 1080 MIDI). Numéro de version en pied de page.

## Base (export du dépôt D_Vault-main)
État de référence pour les contrôles de non-régression.
