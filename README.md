# M3DL by Ryuu

Calculateur de moyenne pour étudiants universitaires algériens. Le projet principal utilise Vite, Three.js et GSAP. Une version simple, sans 3D et sans framework, est disponible dans [`draft/`](./draft/).

## Prérequis

- Node.js 20 ou plus récent
- npm

## Installer et lancer le site principal

```bash
npm install
npm run dev
```

Pour une installation propre et reproductible à partir de `package-lock.json`, utilisez `npm ci` à la place de `npm install`.

Ouvrez ensuite l'adresse affichée par Vite, généralement `http://localhost:5173`.

## Créer la version de production

```bash
npm run build
npm run preview
```

Le résultat de production du site principal est généré dans `dist/`.

## Modifier la pondération 60% / 40% d'une matière

La pondération se règle séparément pour chaque matière dans le formulaire **Ajouter une matière**. Vous pouvez modifier le pourcentage de l'examen ou du contrôle continu avant d'ajouter la matière. L'autre valeur est ajustée automatiquement afin que le total reste toujours égal à 100%.

- Avec **TD + TP**, la part du contrôle continu est divisée également entre TD et TP.
- Avec **TD seulement** ou **TP seulement**, toute la part du contrôle continu est utilisée.
- Avec **Examen seulement**, la note d'examen compte pour 100%.

Chaque matière sauvegarde sa propre pondération. Lorsqu'une matière est modifiée, sa répartition est rechargée dans le formulaire.

La valeur utilisée par défaut pour une nouvelle matière est 60% examen / 40% contrôle continu.

Une case de note laissée vide est calculée comme 0 dans la moyenne de la matière. Renseignez les notes disponibles avant d'interpréter le résultat affiché.

Le formulaire accepte des notes de 0 à 20 par pas de 0,25 et un coefficient entier de 1 à 10 pour chaque matière.

Les suggestions de matières dépendent de l'année et du semestre sélectionnés. Choisir une suggestion remplit son nom, son coefficient et son type de contrôle ; les notes restent à saisir. Vous pouvez aussi écrire un nom de matière librement.

Exemple avec **TD + TP** : examen 12, TD 14 et TP 16 donnent `12 × 0,60 + 14 × 0,20 + 16 × 0,20 = 13,20`. Les deux notes de contrôle continu reçoivent chacune la moitié des 40%.

La moyenne du semestre tient compte du coefficient de chaque matière : une note de 13 avec coefficient 2 et une note de 11 avec coefficient 1 donnent `(13 × 2 + 11 × 1) / 3 = 12,33`. Lorsque les deux semestres sont renseignés, la moyenne annuelle est leur moyenne simple.

Le calcul arrondit chaque moyenne de matière à deux décimales avant de calculer la moyenne pondérée du semestre. Il arrondit ensuite la moyenne du semestre, puis la moyenne annuelle, à deux décimales. Cette succession d'arrondis peut expliquer un écart de 0,01 avec un calcul effectué sans arrondi intermédiaire.

Le statut annuel affiché par le site principal utilise un seuil fixe de 10/20 : une moyenne annuelle d'au moins 10 est marquée comme admise. Ce statut est calculé par l'application à partir des notes saisies.

Le site principal n'affiche une moyenne annuelle que si les deux semestres contiennent au moins une matière. Pour une moyenne annuelle positive, il affiche **Admis(e)** à partir de 10, **Rattrapage** de 9 inclus à moins de 10, et **Redoublement** en dessous de 9. Une moyenne annuelle de 0 est affichée comme **Données incomplètes**.

## Version simple sans 3D

Le dossier `draft/` est un site autonome et séparé du projet Vite principal. Il possède ses propres fichiers et ses propres instructions dans `draft/README.md`.

## Données et sauvegarde

Les deux versions enregistrent les matières dans le stockage local du navigateur, avec des données séparées. Ouvrir la version simple ne transfère pas les matières du site principal. Pour conserver une copie des notes du site principal avant d'effacer les données du navigateur ou de changer d'appareil, utilisez ses boutons de sauvegarde et de chargement de fichier JSON.

Le stockage local dépend aussi de l'adresse du site : les matières saisies sur `http://localhost:5173` ne s'affichent pas automatiquement sur un domaine déployé. Exportez un fichier JSON depuis la première adresse, puis importez-le sur la seconde pour retrouver les matières.

Le chargement d'un fichier JSON valide remplace les données actuellement affichées dans le site principal et enregistre immédiatement le contenu importé dans le navigateur. Exportez d'abord les données présentes si vous souhaitez pouvoir les restaurer.

Si **Charger** refuse un fichier, vérifiez qu'il s'agit d'un JSON exporté par **Sauvegarder**. L'importation attend des données pour les cinq années, avec deux listes de matières par année ; un fichier JSON quelconque ne suffit pas.

Pour déplacer vos notes vers un autre navigateur ou appareil : cliquez sur **Sauvegarder** dans le site principal, conservez le fichier JSON téléchargé, puis ouvrez le site principal sur l'autre appareil et cliquez sur **Charger** pour sélectionner ce fichier. Vérifiez les matières affichées après l'importation. Le fichier contient vos notes : gardez-le dans un emplacement privé.

Le nom du fichier exporté indique l'année affichée au moment de la sauvegarde, mais son contenu comprend les matières enregistrées pour les cinq années. Une seule sauvegarde suffit donc pour conserver toutes les années saisies dans le site principal.

Le bouton **Partager mes résultats** prépare un texte avec l'année, le semestre et leurs moyennes disponibles. Il ne contient pas les matières ni leurs notes individuelles. Sur un appareil compatible, le site ouvre le menu de partage ; sinon, il copie ce texte dans le presse-papiers. Pour transférer toutes vos matières, utilisez **Sauvegarder** et **Charger** plutôt que ce bouton.

## Scripts

- `npm run dev` — serveur de développement
- `npm run build` — build de production
- `npm run preview` — prévisualisation du build

## Journal de maintenance

- 2026-12-17 — `npm run build` a réussi. Vite signale que le bundle JavaScript minifié dépasse 500 Ko ; envisager de séparer le code si le temps de chargement devient gênant.
- 2026-12-28 — Nouveau build de production réussi ; l'avertissement Vite persiste pour le bundle JavaScript de 520,09 Ko.
