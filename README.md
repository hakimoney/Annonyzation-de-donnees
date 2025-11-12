# Devoir – Anonymisation des Données

Ce dépôt regroupe plusieurs notebooks Jupyter et un script R consacrés à l’anonymisation des données (k‑anonymity, suppression locale, études de cas) ainsi qu’à l’usage de sdcMicro côté R.

## Objectifs
- Présenter et expérimenter différentes méthodes d’anonymisation.
- Illustrer la suppression locale et d’autres techniques de protection.
- Montrer un flux de travail Python (Jupyter) et R (sdcMicro).

## Contenu du dépôt
- `methode.ipynb` : panorama des méthodes d’anonymisation et démonstrations.
- `local_supression.ipynb` : implémentation et exemples de suppression locale.
- `CaseStudy01.ipynb` : étude de cas complète (préparation → anonymisation → évaluation).
- `Notebook1.ipynb`, `Notebook2.ipynb` : notebooks d’exploration/expérimentation complémentaires.
- `Task2_EIA_API_sdcMicro.R` : script R illustrant l’usage de `sdcMicro` (et potentiellement d’une API) pour l’anonymisation.

Si des jeux de données sont requis, placez‑les dans un dossier `data/` (à créer si nécessaire) et adaptez les chemins dans les notebooks.

## Prérequis
### Python
- Python 3.9 ou plus récent
- Jupyter (`notebook` ou `lab`)
- Bibliothèques courantes de data science (selon besoins des notebooks) : `pandas`, `numpy`, éventuellement `matplotlib`/`seaborn`, `scikit-learn`.

### R
- R 4.0+ (recommandé)
- Packages : `sdcMicro` (principal), et selon le script `Task2_EIA_API_sdcMicro.R`, possiblement `httr`, `jsonlite`, `tidyverse`.

## Installation rapide
### Environnement Python
1. Créer et activer un environnement virtuel (ex. sous Windows PowerShell) :
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Installer les dépendances minimales :
   ```powershell
   pip install -U pip
   pip install notebook jupyterlab pandas numpy matplotlib seaborn scikit-learn
   ```

### Environnement R
Dans R/RStudio :
```r
install.packages(c("sdcMicro", "httr", "jsonlite", "tidyverse"))
```

## Exécution
### Ouvrir les notebooks Jupyter
```powershell
jupyter lab
# ou
jupyter notebook
```
Puis ouvrir les fichiers `methode.ipynb`, `local_supression.ipynb`, `CaseStudy01.ipynb`, `Notebook1.ipynb`, `Notebook2.ipynb` et exécuter les cellules dans l’ordre.

### Lancer le script R sdcMicro
- Via RStudio : ouvrir `Task2_EIA_API_sdcMicro.R` et exécuter les blocs.
- En ligne de commande :
  ```powershell
  Rscript Task2_EIA_API_sdcMicro.R
  ```

## Bonnes pratiques d’anonymisation
- Identifier les quasi‑identifiants (QI) et les variables sensibles (SV) avant le traitement.
- Définir un critère (ex. k‑anonymity) et vérifier son respect après transformation.
- Documenter les suppressions locales, généralisations, et perturbations appliquées.
- Évaluer l’utilité des données (qualité/variance) après anonymisation.

## Organisation suggérée
- `data/` : données sources (non versionnées si sensibles).
- `outputs/` : résultats anonymisés, rapports, graphiques.
- `notebooks/` (optionnel) : si vous préférez regrouper les notebooks.

## Dépannage
- Problèmes d’import de librairies Python : vérifier l’activation de l’environnement virtuel et réinstaller les packages.
- Erreurs sdcMicro : vérifier la version du package et la présence des colonnes attendues (QI/SV) dans les data.frames.
- Chemins de fichiers : adapter les chemins relatifs dans les notebooks selon l’emplacement de vos données.

## Licence et attribution
Précisez la licence de votre choix ici (ex. MIT) et mentionnez, si applicable, les sources de données utilisées.

