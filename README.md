# Maintenance du site

## Où se trouve le site

- Dépôt GitHub : [`parents-sg4/parents-sg4.github.io`](https://github.com/parents-sg4/parents-sg4.github.io)
- Branche de publication : `main`
- Source GitHub Pages : racine du dépôt
- Adresse publique : <https://parents-sg4.github.io/>
- La page publiée est un site HTML statique.

## Fichiers

- `index.html` contient la page, son texte et ses styles CSS intégrés.
- `lycee-sophie-germain-1773416.webp` est l’image décorative d’arrière-plan référencée depuis `index.html`.
- `statuts-aisg.pdf` est le PDF des statuts lié depuis la page.
- `documents/Recapitulatif heures manquees - oct-dec 2026 - 3 niveaux.pdf` rassemble les tableaux de Seconde, Première et Terminale en six pages et est affiché dans la page.
- Garder les fichiers à ces chemins : les liens de la page sont relatifs.
- Ne publier que les fichiers nécessaires au site. Le reste du dossier AssoParents contient des documents de travail qui n’ont pas vocation à être publiés.

## Règles de modification

- Le texte est soigneusement pesé. Ne pas le reformuler, corriger ou raccourcir sans demande explicite.
- Dans le workspace AssoParents, le texte de référence du flyer est `Communication/Flyers/Markdown/flyer_asso.md`. Si ce fichier n’est pas accessible, demander le texte de référence avant une modification éditoriale.
- Reprendre les formulations du flyer validé, notamment « association indépendante » et « collectif indépendant ».
- L’adresse de contact affichée est `parents.sg4@gmail.com`. Ne pas la remplacer sans instruction.
- L’image est décorative : la traiter comme un arrière-plan, pas comme une illustration porteuse d’information.
- Conserver un fort contraste. Le CSS applique un voile blanc de 82 % au-dessus de la photo ; ne pas le réduire sans vérifier la lisibilité du texte.
- Sur les petits écrans, l’arrière-plan utilise le défilement normal plutôt que `fixed`.

## Mise à jour et vérification

1. Copier `index.html`, l’image, le PDF des statuts et le dossier `documents/` depuis la version générée.
2. Relire le texte dans le navigateur et vérifier que l’image et le PDF des heures manquées s’affichent correctement.
3. Vérifier le rendu sur grand écran et sur téléphone, surtout le contraste derrière le titre, les paragraphes et le contact.
4. Publier les fichiers modifiés sur la branche `main`. GitHub Pages lance alors automatiquement son déploiement.
5. Vérifier que le workflow Pages a réussi et que la page publique affiche bien la modification.
