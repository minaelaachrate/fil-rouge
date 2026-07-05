# 📊 Étape 5 : Analyse Exploratoire des Données (EDA)

---

## 🔹 1. Objectifs de l'EDA SyntraCare
L'Analyse Exploratoire des Données permet de valider la distribution de nos données nettoyées et de quantifier l'impact de nos **règles métiers** avant la phase de visualisation. Elle sert de pont entre le script de nettoyage Python et le rapport décisionnel Power BI.

---

## 🔹 2. Protocoles d'Analyse Implémentés

### A. Contrôle d'Intégrité de la Donnée
* **Indicateur :** Calcul du taux de complétude sur les colonnes décisionnelles `Valeur_INR_Actuelle` et `Dose_Warfarine_mg`.
* **Seuil de tolérance :** 0% de valeurs manquantes (`NaN`) tolérées après l'application du filtre de l'étape 2.

### B. Analyse Descriptive Centrale
* Extraction automatique des métriques clés sur l'ensemble de la cohorte de patients réels de l'IWPC :
  * **Moyenne & Médiane :** Permet d'identifier le profil anthropométrique type (Poids moyen, Taille moyenne) du patient traité.
  * **Écart-type & Quartiles :** Permet de mesurer la dispersion des valeurs d'INR réelles par rapport aux cibles théoriques prescrites.

### C. Analyse des Variables Catégorielles et Métiers
* Évaluation statistique des volumes de patients ventilés à travers nos indicateurs calculés :
  * Proportion exacte de patients classés en 🔴 `1 - Urgence Critique`.
  * Pourcentage de la cohorte subissant un 🔴 `Surdosage` ou un 🔵 `Sous-dosage`.

### D. Croisement Bio-Informatique (Pharmacogénétique)
* **Objectif :** Analyser la corrélation entre les marqueurs génétiques (`Genotype_VKORC1` / `Genotype_CYP2C9`) et les anomalies de dosage détectées. 
* *Cette analyse permet de prouver cliniquement si un profil génétique spécifique est surreprésenté dans la catégorie des patients en surdosage, validant ainsi l'utilité des données de PharmGKB.*

---

## 🔹 3. Plus-value pour le Dashboard Power BI
Les résultats de cette EDA fournissent les chiffres exacts de référence (les "KPIs de contrôle"). Ils permettent de vérifier la cohérence des cartes de données (*Cards*), des filtres dynamiques (*Slicers*) et des alertes visuelles qui seront configurés lors de l'étape finale sur Power BI.