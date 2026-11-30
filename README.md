# Stock pièces ICS-6000

Application web de gestion du stock de pièces de rechange et du plan de maintenance d’un Dionex ICS-6000 (côté cations analytique, côté anions capillaire, RFIC).

Le catalogue (85 pièces avec références Thermo) et les 16 tâches de maintenance viennent de l’annexe B et du chapitre 8 du manuel opérateur ICS-6000 (doc. 22181-97002, rév. 03). L’appli tient dans `index.html` ; `config.js` sert seulement au stock partagé (voir plus bas). La vue 3D charge la bibliothèque three.js depuis cdnjs : elle demande une connexion internet.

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
- **`config.js` rempli avec une base Firebase** : un seul stock pour toute l’équipe. Quand quelqu’un modifie une quantité, tous ceux qui ont le lien ouvert la voient changer en quelques secondes, sans compte Claude ni compte personnel.

## Stock partagé avec Firebase (gratuit, environ 10 minutes)

GitHub Pages ne fait qu’héberger des fichiers : il faut une base de données en ligne pour partager le stock. Firebase (Google) est gratuit pour cet usage : la formule gratuite permet des dizaines de milliers de lectures et d’écritures par jour, bien plus qu’un labo n’en fait.

1. Allez sur https://console.firebase.google.com avec un compte Google (idéalement un compte du labo) et créez un projet, par exemple `stock-ics6000`. Google Analytics n’est pas nécessaire.
2. Dans le menu **Build › Firestore Database**, cliquez sur **Créer une base de données**, choisissez une région européenne et le **mode production**.
3. Dans l’onglet **Règles** de Firestore, remplacez tout le contenu par celui du fichier `firestore.rules`, puis **Publier**.
4. Revenez à la page d’accueil du projet, cliquez sur l’icône **Web** (`</>`) pour ajouter une application, donnez-lui un nom, sans cocher Firebase Hosting. Firebase affiche un bloc `firebaseConfig = { apiKey: …, projectId: …, … }`.
5. Sur GitHub, ouvrez `config.js`, cliquez sur le crayon (**Edit**), remplacez `null` par ce bloc entre accolades (comme dans l’exemple du fichier), puis **Commit changes**.
6. Ouvrez l’appli (`https://<votre-compte>.github.io/stock-ics6000/`) et cliquez sur **Créer le stock du labo**, puis sur **Charger le catalogue ICS-6000**. Pour reprendre les quantités de la version Claude, utilisez plutôt **Importer une sauvegarde** avec un fichier exporté depuis Claude.
7. En bas de l’onglet Stock, **Copier le lien à partager** donne l’adresse complète, avec `?labo=…` à la fin. Envoyez ce lien à l’équipe : c’est lui qui donne accès au stock.

### Sécurité, à savoir

- La clé `apiKey` de `config.js` n’est pas un secret : Firebase prévoit qu’elle soit visible. Ce qui protège le stock, ce sont les règles et le code du labo à la fin du lien.
- Toute personne qui a le lien complet peut lire et modifier le stock. Ne le publiez pas, partagez-le seulement avec l’équipe.
- Il n’y a pas de comptes : chacun peut indiquer son prénom en bas de l’onglet Stock pour qu’il apparaisse dans l’historique.
- Exportez une sauvegarde de temps en temps : si quelqu’un supprime des pièces par erreur, vous pourrez la réimporter.
- Si le lien circule trop, cliquez sur **Changer de stock**, créez un nouveau stock, importez la dernière sauvegarde et envoyez le nouveau lien.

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
