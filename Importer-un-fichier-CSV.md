# Importer des BPF depuis un fichier CSV
BpfMgr offre la possibilité d'importer des BPF depuis un fichier CSV (tableur)

# Format du fichier CSV
## Colonnes
Le fichier CSV doit contenir deux colonnes, dont la première est la ville et la seconde la date.
## Ville
Lors de l'import du fichier CSV, vous serez prévenu si une ville ne fonctionne pas. Cela est probablement dû a une erreur de syntaxe (tirets, espaces...). Nous vous suggèrons d'ajouter les bpf qui ne s'importent pas automatiquement "à la main"
## Date
Le format de date dans la colonne date doit être aaaa-mm-jj (2020-05-02)
## Séparateur
Les séparateurs du fichier CSV doivent être des points-virgules.

# Encodage du fichier
Le fichier doit être encodé en UTF-8. Voici la procédure pour faire ceci sur Windows.
* Exporter le fichier en CSV depuis le tableur
* Changer l'extension du fichier (renommer) en `.txt`
* Ouvrir ce fichier
* Faire Fichier>Enregistrer Sous
* Sélectionner `Tous les fichiers`
* Nommer le fichier en `.csv`
* Sélectionner `UTF-8` dans Encodage
* Appuyer sur `Enregistrer`<br/>
_Si vous utilisez un autre système d'exploitation, vous trouverez en ligne la procédure adaptée_

# Exemple de fichier
```
ville;date;
aulus-les-bains;2021-07-18;
```
| **ville**       | **date**   |
|-----------------|------------|
| aulus-les-bains | 2021-07-18 |