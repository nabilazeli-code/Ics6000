# Stock pièces ICS-6000

Application web de gestion du stock de pièces de rechange et du plan de maintenance d’un Dionex ICS-6000 (côté cations analytique, côté anions capillaire, RFIC).

Deux catalogues sont fournis : cations analytique et anions capillaire (85 pièces, 16 tâches de maintenance), ou cations et anions analytiques (66 pièces, 14 tâches). Ils viennent de l’annexe B et du chapitre 8 du manuel opérateur ICS-6000 (doc. 22181-97002, rév. 03). L’appli tient dans `index.html` ; `config.js` sert seulement au stock partagé (voir plus bas). La vue 3D charge la bibliothèque three.js depuis cdnjs : elle demande une connexion internet.

Les schémas sont des dessins simplifiés réalisés pour l’appli, pas des reproductions du manuel Thermo : chaque schéma renvoie à la figure et à la page correspondantes du manuel.

## Mettre l’application sur GitHub

1. Créez un dépôt sur github.com (bouton **New repository**), par exemple `stock-ics6000`.
2. Dans le dépôt, cliquez sur **Add file › Upload files** et déposez `index.html`, `config.js`, `firestore.rules` et `README.md`, puis **Commit changes**.
3. Pour l’ouvrir en ligne : **Settings › Pages**, source **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une minute, l’appli est disponible à l’adresse `https://<votre-compte>.github.io/stock-ics6000/`.

Par la ligne de commande :

```bash
git init stock-ics6000 && cd stock-ics6000
cp /chemin/vers/{index.html,config.js,firestore.rules,README.md} .
git add . && git commit -m "Stock pièces ICS-6000"
git branch -M main
git remote add origin https://github.com/<votre-compte>/stock-ics6000.git
git push -u origin main
```

Pour télécharger l’appli depuis GitHub sur un autre poste : **Code › Download ZIP**, puis ouvrez `index.html` dans un navigateur.

## Où sont les données

Deux modes, selon le fichier `config.js` :

- **`config.js` laissé à `null`** : chaque navigateur garde son propre stock. On transfère les données avec « Exporter une sauvegarde » puis « Importer une sauvegarde » (en bas de l’onglet Stock).
- **`config.js` rempli avec une base Firebase** : des stocks partagés, chacun protégé par un mot de passe. Quand quelqu’un modifie une quantité, tous ceux qui ont ouvert le même stock la voient changer en quelques secondes, sans compte Claude ni compte personnel.

## Stock partagé avec Firebase (gratuit, environ 10 minutes)

GitHub Pages ne fait qu’héberger des fichiers : il faut une base de données en ligne pour partager le stock. Firebase (Google) est gratuit pour cet usage : la formule gratuite permet des dizaines de milliers de lectures et d’écritures par jour, bien plus qu’un labo n’en fait.

1. Allez sur https://console.firebase.google.com avec un compte Google (idéalement un compte du labo) et créez un projet, par exemple `stock-ics6000`. Google Analytics n’est pas nécessaire.
2. Dans le menu **Build › Firestore Database**, cliquez sur **Créer une base de données**, choisissez une région européenne et le **mode production**.
3. Dans l’onglet **Règles** de Firestore, remplacez tout le contenu par celui du fichier `firestore.rules`, puis **Publier**.
4. Revenez à la page d’accueil du projet, cliquez sur l’icône **Web** (`</>`) pour ajouter une application, donnez-lui un nom, sans cocher Firebase Hosting. Firebase affiche un bloc `firebaseConfig = { apiKey: …, projectId: …, … }`.
5. Sur GitHub, ouvrez `config.js`, cliquez sur le crayon (**Edit**), remplacez `null` par ce bloc entre accolades (comme dans l’exemple du fichier), puis **Commit changes**.
6. Ouvrez l’appli (`https://<votre-compte>.github.io/<dépôt>/`) et entrez le mot de passe d’un stock. La première fois, l’appli indique qu’aucun stock ne correspond : donnez-lui un nom et choisissez la configuration de l’appareil, puis **Créer ce stock**. Le catalogue correspondant est chargé.
7. Recommencez avec **Changer de stock** (en bas de l’onglet Stock) pour chaque autre stock, avec son propre mot de passe.
8. Envoyez à chaque équipe l’adresse de l’appli et le mot de passe de son stock, par un canal privé.

### Plusieurs stocks, un mot de passe chacun

- Chaque mot de passe ouvre un stock différent. Deux configurations sont proposées à la création : ICS-6000 cations analytique et anions capillaire (85 pièces), ou cations et anions analytiques (66 pièces).
- Les majuscules et les espaces du mot de passe ne comptent pas.
- Les mots de passe ne sont écrits nulle part dans ce dépôt : l’appli en calcule une empreinte qui sert d’adresse au stock dans Firebase. Un stock est donc introuvable sans son mot de passe.
- L’appli retient le dernier stock ouvert sur chaque appareil ; **Changer de stock** permet d’en ouvrir un autre.

### Sécurité, à savoir

- La clé `apiKey` de `config.js` n’est pas un secret : Firebase prévoit qu’elle soit visible. Ce qui protège chaque stock, ce sont les règles de `firestore.rules` et son mot de passe.
- Toute personne qui connaît le mot de passe d’un stock peut le lire et le modifier. Choisissez des mots de passe difficiles à deviner et ne les publiez pas.
- Il n’y a pas de comptes : chacun peut indiquer son prénom en bas de l’onglet Stock pour qu’il apparaisse dans l’historique.
- Exportez une sauvegarde de temps en temps : si quelqu’un supprime des pièces par erreur, vous pourrez la réimporter.
- Pour changer le mot de passe d’un stock : exportez une sauvegarde, ouvrez l’appli avec le nouveau mot de passe, créez le stock, puis importez la sauvegarde.

## Fonctions

- **Stock** : quantités modifiables avec −/+, seuil minimum, emplacement, note, filtre par module.
- **À commander** : pièces sous le seuil, export CSV pour Excel (séparateur point-virgule).
- **Maintenance** : tâches quotidiennes, hebdomadaires, périodiques et annuelles par module (DP, EG, DC). « Marquer comme faite » enregistre la date, calcule la prochaine échéance et retire du stock les pièces utilisées.
- **Historique** : entrées, sorties, inventaires et maintenances.
- **Schémas** : vue éclatée de la tête de pompe (en 2D et en 3D), module pompes, générateur d’éluant, IC Cube, module DC, circuits cations et anions, passeur AS-AP. Touchez un élément pour voir les pièces du stock correspondantes ; la fiche de chaque pièce montre où elle se trouve.

## Points à vérifier

- Les colonnes du catalogue sont des exemples (CG16/CS16, AG18/AS18-4µm) : remplacez-les par celles de vos méthodes.
- L’aiguille, le port d’injection et la ligne de transfert de l’AS-AP n’ont pas de référence : elles figurent dans le manuel AS-AP (doc. 065361).
- Les références Thermo peuvent évoluer : confirmez-les auprès de votre représentant avant une commande importante.
