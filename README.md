# Facteurs de risque du diabète chez les femmes

> Analyse de la **Pima Indians Diabetes Database** — Mini-projet, Groupe 7 « Santé publique »

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)
![pandas](https://img.shields.io/badge/pandas-seaborn-green)

| | |
|---|---|
| **Filière** | Informatique Décisionnelle et Intelligence Artificielle |
| **Établissement** | École Supérieure de Technologie, Université Mohammed Premier, Oujda |
| **Année universitaire** | 2026/2027 |
| **Réalisé par** | Bouyala Ouissam, Benchinech Safae |
| **Demandé par** | Pr. Taha-Amine Miri |

---

## Sommaire

1. [Contexte et problématique](#1-contexte-et-problématique)
2. [Description des données](#2-description-des-données)
3. [Structure du dépôt](#3-structure-du-dépôt)
4. [Installation et exécution](#4-installation-et-exécution)
5. [Exploration](#5-exploration)
6. [Nettoyage des données](#6-nettoyage-des-données)
7. [Découvertes](#7-découvertes)
8. [Recommandations](#8-recommandations)
9. [Limites de l'étude](#9-limites-de-létude)
10. [Conclusion](#10-conclusion)
11. [Méthodes utilisées](#11-méthodes-utilisées)
12. [Pistes d'amélioration](#12-pistes-damélioration)
13. [Source des données](#13-source-des-données)

---

## 1. Contexte et problématique

Le diabète est l'une des maladies chroniques les plus répandues dans le monde, et il touche de nombreuses femmes sans qu'elles le sachent. Le repérer tôt permet de mieux le prévenir et de le prendre en charge avant l'apparition de complications.

Nous jouons le rôle de **data analysts** dans un centre de recherche en santé publique qui étudie les facteurs de risque du diabète chez les femmes. Le centre ne demande pas un modèle de plus : il veut savoir **où agir**.

> **Problématique : quels signaux simples permettent de repérer les femmes à risque de diabète, et à qui une campagne de prévention doit-elle s'adresser en priorité ?**

Nous répondons à quatre questions :
1. Quelles variables distinguent le plus les diabétiques des non-diabétiques ?
2. Quel est le lien entre l'âge et le risque ?
3. Quelles valeurs manquantes ou suspectes faut-il traiter avant l'analyse ?
4. Quelles conclusions en tirer pour une campagne de prévention ?

**Démarche en quatre étapes** : exploration des données → découvertes → recommandation pour le terrain → conclusion.

---

## 2. Description des données

Source : Pima Indians Diabetes Database (Kaggle / UCI) — **768 patientes de 21 ans et plus**, 8 mesures médicales et 1 diagnostic. Fichier : [`data/raw/diabetes.csv`](data/raw/diabetes.csv).

| Variable | Description | Unité |
|---|---|---|
| `Pregnancies` | Nombre de grossesses | nombre |
| `Glucose` | Glycémie (test de tolérance au glucose) | mg/dL |
| `BloodPressure` | Pression artérielle diastolique | mm Hg |
| `SkinThickness` | Épaisseur du pli cutané du triceps | mm |
| `Insulin` | Insulinémie à 2 h | mu U/ml |
| `BMI` | Indice de masse corporelle (IMC) | kg/m² |
| `DiabetesPedigreeFunction` | Score d'hérédité (antécédents familiaux de diabète) | score |
| `Age` | Âge | années |
| `Outcome` | Diagnostic : **1** = diabétique, **0** = non diabétique | binaire |

---

## 3. Structure du dépôt

```
diabetes-risk-factors-pima/
├── README.md                          ← documentation complète du projet
├── requirements.txt                   ← dépendances Python
├── .gitignore
├── data/
│   ├── raw/diabetes.csv               ← données d'origine (non modifiées)
│   └── processed/diabetes_nettoye.csv ← données après nettoyage
├── notebooks/
│   └── Notebook_Pima_Diabete.ipynb    ← analyse complète et reproductible
└── figures/                           ← graphiques générés par le notebook
    ├── 01_repartition.png
    ├── 02_zeros.png
    ├── 03_comparaison.png
    ├── 04_correlations.png
    ├── 04b_matrice_correlation.png
    ├── 05_age.png
    ├── 06_profils.png
    └── 07_profils_cibles.png
```

| Élément | Lien |
|---|---|
| Notebook d'analyse | [`notebooks/Notebook_Pima_Diabete.ipynb`](notebooks/Notebook_Pima_Diabete.ipynb) |
| Données brutes | [`data/raw/diabetes.csv`](data/raw/diabetes.csv) |
| Données nettoyées | [`data/processed/diabetes_nettoye.csv`](data/processed/diabetes_nettoye.csv) |
| Dossier des figures | [`figures/`](figures/) |

---

## 4. Installation et exécution

**Technologies** : Python 3.10+, pandas, numpy, matplotlib, seaborn, scipy, Jupyter.

```bash
# 1. Cloner le dépôt
git clone https://github.com/ouissambouyala25-cyber/diabetes-risk-factors-pima_.git
cd diabetes-risk-factors-pima

# 2. (Recommandé) créer un environnement virtuel
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Lancer le notebook (depuis son dossier : les chemins sont relatifs)
cd notebooks
jupyter notebook Notebook_Pima_Diabete.ipynb
```

Exécuter toutes les cellules régénère les graphiques dans `figures/` et le fichier `data/processed/diabetes_nettoye.csv`. Aucun tirage aléatoire n'est utilisé : les résultats sont identiques à chaque exécution.

**Structure du notebook**

| Partie | Contenu |
|---|---|
| 0 | Imports et réglages (palette, dossier `figures/`) |
| 1 | Chargement des données |
| 2 | Répartition diabétiques / non diabétiques |
| 3 | Détection des zéros impossibles |
| 4 | Nettoyage : zéros → NaN → médiane globale |
| 5 | Comparaison des groupes (moyennes, boxplots) |
| 6 | Tests de Mann-Whitney |
| 7 | Corrélations (barres + matrice) |
| 8 | Âge : tranches, corrélation, test du khi-deux |
| 9 | Cumul glucose × IMC |
| 10 | Profils à cibler |
| 11 | Sauvegarde du fichier nettoyé |

---

## 5. Exploration

### Répartition du diagnostic

La maladie n'est pas rare dans cet échantillon : **268 patientes sur 768 sont diabétiques, soit 34,9 %** (environ une sur trois). Les deux groupes sont assez équilibrés pour être comparés directement.

![Répartition du diagnostic dans l'échantillon](figures/01_repartition.png)
*Figure 1 — Répartition du diagnostic dans l'échantillon (768 patientes).* · [voir le fichier](figures/01_repartition.png)

### Valeurs suspectes : des zéros impossibles

Aucune valeur manquante n'est déclarée dans le fichier. Pourtant, de nombreuses mesures valent **0**, ce qui est impossible chez une patiente vivante pour une glycémie, une pression artérielle ou un IMC. Ce sont des **valeurs manquantes déguisées**. (Pour `Pregnancies`, 0 reste valide.)

| Variable | Nombre de zéros | Part |
|---|---|---|
| `Insulin` | 374 | 48,7 % |
| `SkinThickness` | 227 | 29,6 % |
| `BloodPressure` | 35 | 4,6 % |
| `BMI` | 11 | 1,4 % |
| `Glucose` | 5 | 0,7 % |

![Part de valeurs égales à 0 par variable](figures/02_zeros.png)
*Figure 2 — Part de valeurs égales à 0 par variable.* · [voir le fichier](figures/02_zeros.png)

---

## 6. Nettoyage des données

**Traitement** : zéros impossibles → valeurs manquantes (`NaN`) → **médiane globale** de chaque colonne (moins sensible aux valeurs extrêmes que la moyenne).

```python
cols_zero = ["Glucose", "BloodPressure", "SkinThickness", "Insulin", "BMI"]
df_propre = df.copy()
df_propre[cols_zero] = df_propre[cols_zero].replace(0, np.nan)
for col in cols_zero:
    df_propre[col] = df_propre[col].fillna(df_propre[col].median())
```

**Choix méthodologique important** : on n'impute **pas** séparément pour les diabétiques et les non-diabétiques. Cela reviendrait à utiliser le diagnostic pour remplir les données et gonflerait artificiellement l'écart entre les groupes.

**Limite assumée** : l'insuline et le pli cutané sont si incomplets que leurs résultats doivent être lus avec prudence.

Résultat : [`data/processed/diabetes_nettoye.csv`](data/processed/diabetes_nettoye.csv), sans aucune valeur manquante.

---

## 7. Découvertes

### 7.1 Les variables qui distinguent les diabétiques

Toutes les variables sont plus élevées chez les diabétiques, et les tests de **Mann-Whitney** les jugent toutes significativement différentes (p < 0,05). Mais la significativité ne dit pas l'ampleur : ce qui compte, c'est l'écart et la force du lien avec le diagnostic.

| Variable | Non diabétiques | Diabétiques | Écart | Corrélation avec le diagnostic |
|---|---|---|---|---|
| **Glucose** | 110,7 | 142,1 | +28 % | **0,49** |
| **IMC** | 30,9 | 35,4 | +15 % | 0,31 |
| **Âge (ans)** | 31,2 | 37,1 | +19 % | 0,24 |
| Grossesses | 3,3 | 4,9 | +48 % | 0,22 |
| Pli cutané (mm) | 27,7 | 31,7 | +14 % | 0,21 |
| Insuline | 127,8 | 164,7 | +29 % | 0,20 |
| Hérédité (DPF) | 0,43 | 0,55 | +28 % | 0,17 |
| Pression artérielle | 70,9 | 75,1 | +6 % | 0,17 |

![Distribution des huit variables selon le diagnostic](figures/03_comparaison.png)
*Figure 3 — Distribution des huit variables selon le diagnostic.* · [voir le fichier](figures/03_comparaison.png)

- Le **glucose** se détache nettement : 142 en moyenne chez les diabétiques contre 111, avec très peu de chevauchement entre les boîtes.
- L'IMC, l'âge et les grossesses vont dans le même sens, de façon moins tranchée.
- Le pli cutané et la pression artérielle se distinguent peu : leurs boîtes se chevauchent largement.
- L'insuline et le pli cutané étant en grande partie reconstitués, on ne leur accorde pas un poids fort.
- Les grossesses ont le plus grand écart relatif (+48 %) mais sont étroitement liées à l'âge (corrélation de 0,54) : ce n'est probablement pas un facteur indépendant.

![Corrélation de chaque variable avec le diagnostic](figures/04_correlations.png)
*Figure 4 — Corrélation de chaque variable avec le diagnostic : le glucose domine (0,49), devant l'IMC (0,31) et l'âge (0,24).* · [voir le fichier](figures/04_correlations.png)

![Matrice de corrélation](figures/04b_matrice_correlation.png)
*Figure 4 bis — Matrice de corrélation entre toutes les variables.* · [voir le fichier](figures/04b_matrice_correlation.png)

### 7.2 L'âge : un risque qui s'envole après 30 ans

| Tranche d'âge | Effectif | Diabétiques | Taux de diabète |
|---|---|---|---|
| 21-30 | 417 | 90 | **21,6 %** |
| 31-40 | 157 | 76 | **48,4 %** |
| 41-50 | 113 | 64 | 56,6 % |
| 51-60 | 54 | 31 | 57,4 % |
| 60+ | 27 | 7 | 25,9 % *(non interprétable)* |

![Taux de diabète par tranche d'âge](figures/05_age.png)
*Figure 5 — Taux de diabète par tranche d'âge.* · [voir le fichier](figures/05_age.png)

- Le taux passe de 21,6 % chez les 21-30 ans à 48,4 % chez les 31-40 ans, puis se stabilise autour de 57 % entre 41 et 60 ans : **le risque plus que double dès la trentaine**.
- La baisse après 60 ans ne repose que sur 27 patientes : elle n'est pas interprétable.
- Le **test du khi-deux** confirme que le lien est réel (χ² = 81,7 ; ddl = 4 ; p ≈ 7,7·10⁻¹⁷).
- La corrélation (r = 0,24) reste modérée : l'âge est un facteur associé au risque, pas une explication suffisante à lui seul.

### 7.3 Des facteurs qui se cumulent

Le risque augmente très régulièrement avec le glucose et avec l'IMC.

| Niveau de glucose (mg/dL) | Taux de diabète |
|---|---|
| < 100 | 8,6 % |
| 100-125 | 28,2 % |
| 126-150 | 45,2 % |
| > 150 | 75,0 % |

| Classe d'IMC | Taux de diabète |
|---|---|
| < 25 (normal) | 6,2 % |
| 25-30 (surpoids) | 24,4 % |
| ≥ 30 (obésité) | 45,6 % |

![Taux de diabète selon le glucose et l'IMC](figures/06_profils.png)
*Figure 6 — Taux de diabète selon le niveau de glucose et la classe d'IMC.* · [voir le fichier](figures/06_profils.png)

---

## 8. Recommandations

### Profils à cibler

| Profil | Effectif | Taux de diabète | Diabétiques repérées |
|---|---|---|---|
| Ensemble des patientes | 768 | 34,9 % | 100 % |
| Glucose ≥ 126 | 297 | 59,3 % | 65,7 % |
| IMC ≥ 30 | 483 | 45,8 % | 82,5 % |
| Âge ≥ 30 ans | 372 | 49,5 % | 68,7 % |
| Glucose ≥ 126 **et** IMC ≥ 30 | 217 | 70,0 % | 56,7 % |
| Glucose ≥ 126 **et** IMC ≥ 30 **et** âge ≥ 30 | 134 | **76,1 %** | 38,1 % |

![Taux de diabète selon les critères cumulés](figures/07_profils_cibles.png)
*Figure 7 — Taux de diabète selon les critères cumulés.* · [voir le fichier](figures/07_profils_cibles.png)

Il existe un **compromis classique entre couverture et précision** : un critère large comme IMC ≥ 30 repère 82,5 % des diabétiques mais mobilise 483 femmes dont plus de la moitié ne sont pas diabétiques. À l'inverse, cumuler glucose, IMC et âge atteint 76 % de précision, au prix de ne repérer que 38 % des diabétiques.

### Campagne en deux temps

1. **Informer largement.** Un message de prévention (alimentation équilibrée, activité physique, suivi du poids) adressé à toutes les femmes en situation d'obésité ou de plus de 30 ans. Ce critère large atteint plus de 80 % des diabétiques de l'échantillon et agit sur des facteurs modifiables.
2. **Dépister en priorité.** Un dépistage de la glycémie proposé d'abord aux femmes qui cumulent glucose élevé, obésité et âge ≥ 30 ans : plus de trois sur quatre sont diabétiques, c'est le meilleur rendement pour les équipes de terrain.

**Vigilance dès 30 ans** : c'est à cet âge que le risque change d'ordre de grandeur (de 22 % à 48 %). Attendre 40 ou 50 ans pour commencer le suivi, c'est arriver trop tard pour une partie des femmes.

---

## 9. Limites de l'étude

- **Population restreinte** : femmes d'origine Pima, âgées d'au moins 21 ans. Les résultats ne sont pas généralisables à toute la population.
- **Valeurs manquantes** très nombreuses pour l'insuline et le pli cutané, imputées par la médiane.
- Les corrélations **n'établissent pas de causalité**.
- **Échantillon modeste** (768 patientes), avec peu de femmes de plus de 60 ans (n = 27).

---

## 10. Conclusion

Ce mini-projet étudie les facteurs de risque du diabète chez les femmes à partir de la Pima Indians Diabetes Database (768 patientes).

- Près d'**une patiente sur trois** est diabétique (34,9 %).
- Des zéros impossibles, surtout pour l'insuline et le pli cutané, ont été remplacés par la médiane **sans utiliser le diagnostic**, pour ne pas fausser l'analyse.
- Le **glucose** est le facteur le plus discriminant, devant l'**IMC** et l'**âge**.
- Le risque **double dès la trentaine** (de 22 % à 48 %).
- Les facteurs **se cumulent** : plus le glucose et l'IMC augmentent, plus la proportion de diabétiques monte.
- Recommandation en deux temps : **prévention large** (obésité ou âge ≥ 30 ans), puis **dépistage prioritaire** des femmes cumulant glucose élevé, obésité et âge ≥ 30 ans, où environ trois femmes sur quatre sont diabétiques.

---

## 11. Méthodes utilisées

| Étape | Méthode |
|---|---|
| Nettoyage | zéros impossibles → valeurs manquantes → médiane globale |
| Comparaison des groupes | moyennes, boxplots, test de **Mann-Whitney** (adapté aux variables non normales) |
| Force du lien | corrélation avec le diagnostic |
| Âge | tranches de 10 ans, corrélation point-bisériale, test du **khi-deux** |
| Profils | taux de diabète et part des diabétiques repérées pour des seuils simples |

Le code complet et les sorties figurent dans [`notebooks/Notebook_Pima_Diabete.ipynb`](notebooks/Notebook_Pima_Diabete.ipynb).

---

## 12. Pistes d'amélioration

- Imputation plus fine (KNN, imputation multiple) avec comparaison des résultats.
- Modèle prédictif (régression logistique, arbre de décision) avec validation croisée.
- Intervalles de confiance sur les taux par profil.
- Validation sur un autre jeu de données.

---

## 13. Source des données

Pima Indians Diabetes Database — National Institute of Diabetes and Digestive and Kidney Diseases (UCI / Kaggle).

---

*Projet réalisé par Bouyala Ouissam et Benchinech Safae, demandé par Pr. Taha-Amine Miri — EST Oujda, 2026/2027.*
