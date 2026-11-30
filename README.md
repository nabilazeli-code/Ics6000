# Stock pièces ICS-6000

Application web de gestion du stock de pièces de rechange et du plan de maintenance d’un Dionex ICS-6000 (côté cations analytique, côté anions capillaire, RFIC).

Le catalogue (85 pièces avec références Thermo) et les 16 tâches de maintenance viennent de l’annexe B et du chapitre 8 du manuel opérateur ICS-6000 (doc. 22181-97002, rév. 03). Tout tient dans un seul fichier, `index.html`, sans serveur ni installation. La vue 3D charge la bibliothèque three.js depuis cdnjs : elle demande une connexion internet.

Les schémas sont des dessins simplifiés réalisés pour l’appli, pas des reproductions du manuel Thermo : chaque schéma renvoie à la figure et à la page correspondantes du manuel.

## Mettre l’application sur GitHub

1. Créez un dépôt sur github.com (bouton **New repository**), par exemple `stock-ics6000`.
2. Dans le dépôt, cliquez sur **Add file › Upload files** et déposez `index.html` et `README.md`, puis **Commit changes**.
3. Pour l’ouvrir en ligne : **Settings › Pages**, source **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une minute, l’appli est disponible à l’adresse `https://<votre-compte>.github.io/stock-ics6000/`.

Par la ligne de commande :

```bash
git init stock-ics6000 && cd stock-ics6000
cp /chemin/vers/index.html /chemin/vers/README.md .
git add . && git commit -m "Stock pièces ICS-6000"
git branch -M main
git remote add origin https://github.com/<votre-compte>/stock-ics6000.git
git push -u origin main
```

Pour télécharger l’appli depuis GitHub sur un autre poste : **Code › Download ZIP**, puis ouvrez `index.html` dans un navigateur.

## Où sont les données

Cette version enregistre le stock dans le navigateur (stockage local). Chaque navigateur, sur chaque poste, a donc son propre stock :

- **Exporter une sauvegarde** (en bas de l’onglet Stock) crée un fichier JSON avec le stock, les maintenances et l’historique.
- **Importer une sauvegarde** remplace les données du navigateur par ce fichier. C’est ainsi qu’on transfère le stock d’un poste à l’autre.
- Vider les données du navigateur efface le stock : exportez régulièrement une sauvegarde.

La version publiée dans Claude, elle, partage un même stock entre toute l’équipe. Pour passer de cette version à celle de GitHub, utilisez **Exporter une sauvegarde** dans Claude, puis **Importer une sauvegarde** ici.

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
