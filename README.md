# Analyse morphologique des manchots (R)

Ce dépôt contient une analyse exploratoire et des visualisations du jeu de données `palmerpenguins` : mesures morphologiques de trois espèces observées dans l’archipel Palmer (Antarctique).

## Données
- Source : package R `palmerpenguins`
- Espèces : Adelie, Chinstrap, Gentoo
- Variables : longueur du bec (bill_length_mm), profondeur du bec (bill_depth_mm), longueur des nageoires (flipper_length_mm), masse (body_mass_g), sexe, année

## Objectifs
- Explorer la variation morphologique entre espèces
- Visualiser distributions et relations (ggplot2)
- Préparer résumé reproductible des résultats

## Prérequis
- R (>= 4.0)
- Packages : tidyverse, palmerpenguins, ggplot2, rmarkdown

Installation rapide :
```r
install.packages(c("tidyverse","palmerpenguins","rmarkdown"))
```

## Utilisation
- Ouvrir `analysis.Rmd` et knit pour générer le rapport HTML ou exécuter `R/script.R`.
- Exemple :
```r
library(palmerpenguins); data("penguins"); glimpse(penguins)
```

## Structure du dépôt
- analysis.Rmd — rapport principal
- scripts/ — analyses et figures
- figures/ — sorties graphiques

## Reproductibilité
Inclure la sortie de `sessionInfo()` et fixer seed (`set.seed(42)`) dans les scripts d’analyse.

## Licence & citation
Licence : MIT (à préciser).  
Si vous utilisez ces données, citez le package `palmerpenguins`.

Contributeurs : ajouter prénom/nom et contact.