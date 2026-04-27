# MLG – Modélisation de la fréquence de sinistres en assurance automobile

## Contexte
Projet réalisé dans le cadre du Master 1 Actuariat à l’ISFA (cours de Modèles Linéaires Généralisés).  
Objectif : prédire le nombre annuel de sinistres pour des polices d’assurance automobile française (responsabilité civile) à l’aide d’un GLM.

## Données
- Source : package `CASdatasets` (R), jeu `freMTPL2freq`
- 678 000 polices, 12 variables : exposition, âge conducteur, puissance du véhicule, bonus‑malus, zone géographique, etc.

## Méthodologie
- **Offset** : `log(Exposure)` pour modéliser le taux de sinistres (nombre par année d’exposition)
- **Modèle de Poisson** : premier ajustement avec lien log
- **Détection de surdispersion** :  
  - Déviance résiduelle / ddl = 0,24 (trompeur à cause des nombreux zéros)  
  - **Pearson χ² / ddl = 1,77** → surdispersion avérée
- **Modèle Binomial Négatif** (`glm.nb` de `MASS`) pour corriger la surdispersion
- **Comparaison** : AIC (Poisson : 216 298, NB : 215 601) → NB meilleur
- **Interprétation** : coefficients exponentiels → facteurs multiplicatifs (augmentation / réduction de la fréquence)

## Principaux résultats (modèle NB)
| Variable | Effet sur la fréquence |
|----------|------------------------|
| BonusMalus | +2,6 % par point |
| Zone E (vs zone A) | +49,8 % |
| Puissance véhicule | +3,3 % par niveau |
| Âge véhicule | –1,1 % par an |

## Fichiers inclus
- `GLM_Rapport.Rmd` : code source R Markdown (reproductible)
- `GLM_Rapport.pdf` : rapport final (10 pages, interprétations et graphiques)

## Exécution du code
1. Ouvrir `GLM_Rapport.Rmd` dans RStudio.
2. Installer les packages : `CASdatasets`, `MASS`, `dplyr`, `ggplot2`, `knitr`.
3. Exécuter le document (Knit → PDF).

## Auteur
Nguyen Thi Hong Anh – M1 Actuariat, ISFA Lyon  
Contact : [Email](nguyenthihonganh.work@gmail.com) | [LinkedIn](https://www.linkedin.com/in/nguyen-thi-hong-anh-335427220/))

## Statut
Projet terminé.
