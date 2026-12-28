# ASTER CASE 3 — Audit & FAIR Evaluation


| Informations | À compléter |
| --- | --- |
| CASE attribué | CASE 3 |
| Membres | Etudiant1, Etudiant2, Etudiant3, Etudiant4 |
| Dépôt GitHub | [Lien du dépôt public] |
| SHA du dernier commit main | [SHA complet] |

## 1. Introduction et objectif
Ce travail vise à examiner la reproductibilité des résultats de deux laboratoires étudiant un traitement expérimental du cancer colorectal (CCR), à partir d'images pédagogiques portant sur le marqueur EpCAM. Notre groupe a réalisé une analyse indépendante avec Fiji/ImageJ, puis exploité les données avec Python afin de comparer nos mesures à celles de Northbridge et de Westhaven.

## 2. Méthodes

### 2.1 Immunohistochimie (IHC)
Neuf images ont été analysées : trois contrôles négatifs (`IHC_NEG_01` à `03`), trois échantillons positifs non traités (`IHC_POS_01` à `03`) et trois échantillons traités (`IHC_TRT_01` à `03`). Le marquage DAB a été quantifié sur l'ensemble de chaque image. La mesure rapportée est la fraction de surface marquée en pourcentage (`dab_area_pct`).

- Déconvolution des couleurs via `Image > Color > Colour Deconvolution` (option H DAB) afin d'isoler la composante DAB correspondant au marquage anti-EpCAM (canal `Colour_2`).
- Application d'un seuillage (`Threshold`) avec une plage fixe `0-180` sur l'intégralité de l'image, identique pour les 9 images (contrôles et échantillons traités), puis `Apply (Convert to Mask)`.
- Mesure de la fraction surfacique (`%Area` correspondant à `dab_area_pct`) via `Analyze > Measure`.

### 2.2 Immunofluorescence (IF)
Trois images ont été analysées : `IF_NEG_01`, `IF_POS_01` et `IF_TRT_01`. Le signal EpCAM est rouge et le marquage nucléaire bleu. L'intensité moyenne du canal rouge (`mean_red`) a été utilisée pour comparer les conditions.

- Immunofluorescence : intensité moyenne (`0-255`) du canal rouge sur l'image entière, sans seuillage ni modification du contraste.
- Comptage : échelle supprimée, seuil `80-255`, `Analyze Particles` avec une taille minimale de `200 px²`, circularité `0-1`, objets en bordure exclus, trous inclus, sans Watershed. Les mêmes paramètres ont été appliqués avant et après traitement.
- Le seuil `40` a été comparé visuellement au seuil `80` sur le canal vert avant traitement. Il fusionnait davantage de cellules voisines et faisait apparaître plus de petits points parasites. Le seuil `80` a donc été retenu, même s'il détecte mal au moins une cellule pâle.
- Comparaison avec les laboratoires :
  - Immunofluorescence : Northbridge (`1,58` ; `64,05` ; `28,81`, sans binarisation) concorde avec nos mesures. Westhaven (`0,00` ; `135,57` ; `42,19`) a binarisé les images (pixels >= 50 -> 255). Sa moyenne reflète la fraction de pixels au-dessus du seuil et non l'intensité du marqueur.
  - Comptage : nos effectifs sont identiques à ceux de Westhaven (seuil 80). Northbridge (seuil 40) rapporte 37 vivantes et 6 mortes avant traitement, puis 29 et 29 après.
  - Interprétation : l'intensité moyenne du rouge est inférieure d'environ 55 % dans l'image traitée par rapport à l'image positive. Le négatif reste très faible. La viabilité apparente passe de `91,23 %` à `50,91 %`, soit environ 40 points de moins.

### 2.3 Comptage vivant/mort
Les images `VIAB_BEFORE.tif` et `VIAB_AFTER.tif` représentent les champs avant et après traitement. Les cellules vertes sont considérées comme vivantes et les rouges comme mortes. La viabilité apparente est calculée ainsi : `live_count / (live_count + dead_count) * 100`.

- Séparation des canaux RGB (`Split Channels`).
- Seuillage sur le canal Green (cellules vivantes) et Red (cellules mortes).
- Séparation des cellules accolées par `Process > Binary > Watershed`.
- Comptage automatique par `Analyze > Analyze Particles` avec les paramètres : taille minimale `200 px²`, pas de maximum, circularité `0-1`, exclusion des objets de bord, option `Summarize` activée, afin d'obtenir `live_count` et `dead_count`.
- Aucune calibration physique n'étant fournie, les surfaces sont exprimées en pixels et les comptages en effectifs cellulaires.

### 2.4 Analyse Python et contrôle qualité
Les données de `measurements_raw.csv` ont été examinées avec Python/Google Colab dans `analysis_starter.ipynb`. Les mesures Fiji ont été regroupées dans `fiji_results.csv`, puis comparées aux résultats des deux laboratoires.

| Anomalie détectée | Ligne concernée | Décision |
| --- | --- | --- |
| Doublon exact | Northbridge, `IHC_NEG_01` (`dab_area_pct`) | une seule occurrence conservée |
| Doublon exact | Westhaven, `IHC_NEG_02` (`dab_area_pct`) | une seule occurrence conservée |
| Valeur manquante | Northbridge, `IHC_NEG_02` (`dab_area_pct`) | ligne supprimée, sans imputation |
| Valeur impossible (140 %) | Westhaven, `IHC_TRT_03` (`dab_area_pct`) | ligne supprimée, sans correction supposée |

| Laboratoire | Avant | Après |
| --- | --- | --- |
| Northbridge | 17 | 15 |
| Westhaven | 17 | 15 |
| Total | 34 | 30 |

Conséquences : après nettoyage, il ne reste que 2 images au lieu de 3 pour Northbridge (contrôle négatif) et pour Westhaven (condition traitée). Les moyennes correspondantes sont donc moins robustes. Le fichier brut est resté intact. Les corrections sont enregistrées uniquement dans la copie `results/measurements_clean.csv`.

## 3. Résultats

### 3.1 Immunohistochimie
Moyennes communiquées pour la fraction de surface marquée (`dab_area_pct`) :

| Condition | Notre groupe | Northbridge | Westhaven |
| --- | --- | --- | --- |
| Contrôle négatif | 0,010 % | 0,069 % | 0,001 % |
| CCR non traité | 61,28 % | 66,61 % | 55,51 % |
| CCR traité | 40,43 % | 47,98 % | 8,72 % |

Dans notre analyse, le marquage moyen passe de `61,28 %` dans la condition positive à `40,43 %` après traitement, soit une diminution de `20,85` points de pourcentage (environ `34,0 %` relativement à la condition positive). Northbridge rapporte également une diminution, plus modérée. Westhaven rapporte une baisse beaucoup plus importante. La tendance est similaire, mais l'amplitude diffère.

![Marquage EpCAM (IHC)](results/figures/ihc_epcam.png)

### 3.2 Immunofluorescence

| Condition | Notre groupe | Northbridge | Westhaven |
| --- | --- | --- | --- |
| Négatif | 1,578 | 1,578 | [à confirmer] |
| Positif | 64,045 | 64,045 | 135,573 |
| Traité | 28,813 | 28,813 | [à confirmer] |

Notre analyse montre un signal rouge faible dans le contrôle négatif, élevé dans la condition positive et réduit dans la condition traitée. Les valeurs communiquées concordent avec Northbridge. Westhaven rapporte notamment une intensité positive supérieure (`135,573`), qui doit être discutée au regard des paramètres de quantification.

### 3.3 Viabilité apparente

| Équipe | Avant traitement | Après traitement |
| --- | --- | --- |
| Notre groupe | 91,23 % | 50,91 % |
| Northbridge | 86,05 % | 50,00 % |
| Westhaven | 91,23 % | 50,91 % |

Dans notre analyse, la viabilité apparente diminue de `91,23 %` à `50,91 %`, soit une baisse de `40,32` points de pourcentage. Cette observation concerne uniquement les champs simulés fournis et ne représente pas une estimation de la viabilité d'une population biologique indépendante.

![Viabilité avant et après traitement](results/figures/viability_before_after.png)

## 4. Comparaison et interprétation
Nos mesures suggèrent une diminution du marquage EpCAM après traitement, en IHC comme en immunofluorescence, ainsi qu'une diminution de la viabilité apparente. Les amplitudes diffèrent entre laboratoires. En IHC, la valeur traitée de Westhaven est particulièrement éloignée de notre mesure et de celle de Northbridge. En IF, Northbridge concorde avec nos valeurs communiquées, tandis que Westhaven présente notamment une intensité positive supérieure.

Ces divergences peuvent être associées aux seuils, à la segmentation, à la correction du fond, à la sélection des régions ou aux paramètres de quantification. Elles ne permettent pas, à elles seules, d'identifier avec certitude la cause des écarts. Les effectifs et les éventuelles mesures manquantes doivent également être pris en compte.

## 5. Conclusion
Notre analyse indépendante met en évidence une diminution du marquage EpCAM après traitement, en IHC et en immunofluorescence, ainsi qu'une baisse de la viabilité apparente dans les champs analysés. Les résultats de Northbridge sont globalement plus proches de nos mesures pour les valeurs communiquées, tandis que certaines valeurs de Westhaven présentent des écarts importants. Ces divergences soulignent l'importance de standardiser les méthodes, les seuils et les paramètres de quantification, et de conserver des preuves vérifiables. Compte tenu du caractère simulé des images et des limites du jeu de données, ces résultats ne démontrent pas l'efficacité biologique réelle du traitement.

## 6. Contributions des membres

| Membre | Contribution à valider |
| --- | --- |
| Etudiant1 | Analyse des 9 images IHC, quantification de la surface marquée, définition des paramètres de mesure et validation de la méthode de quantification par Fiji/ImageJ. |
| Etudiant2 | Analyse des images d’immunofluorescence, quantification de l’intensité du signal EpCAM , évaluation de la viabilité cellulaire et validation de la fiabilité des méthodes de mesure.
| Etudiant3 | Analyse Python, contrôle qualité, comparaison des données et graphiques |
| Etudiant4 | Réalisation des commits et du dépôt dans Git et GitHub, création du fichier `README.md` et soumission |

## 7. Liens vers les preuves

| Élément | Chemin dans le dépôt |
| --- | --- |
| Images originales | `images/` |
| Rapport Northbridge | `NORTHBRIDGE_REPORT.md` |
| Note Westhaven | `WESTHAVEN_MEMO.md` |
| Données brutes | `measurements_raw.csv` |
| Mesures Fiji | `fiji_results.csv` |
| Notebook exécuté | `analysis_starter.ipynb` |
| Résultats / graphiques | `results/` |
| Dépôt GitHub | `[URL à ajouter]` |

## AI & Technical Assistance

L'intelligence artificielle a été utilisée comme outil d'assistance pour la structuration du rapport scientifique, la reformulation de certaines explications et la clarification de certaines étapes de l'analyse Python.

Drafting and Git workflow troubleshooting were assisted by an AI; all repository contents and claims are reviewed by the team.
