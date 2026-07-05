# 📋 Dictionnaire de Données Final - Application SyntraCare

---

## 🔹 1. Données Brutes (Extraites du fichier Excel original)

### 1. `ID_Patient` (Nom d'origine : `PharmGKB Subject ID`)
* **Description :** Identifiant unique anonymisé de chaque patient. Il sert de **Clé Primaire (Primary Key)** dans la base de données pour éviter tout chevauchement et faciliter le suivi sans révéler l'identité réelle du patient (protection de la vie privée).

### 2. `Genre` (Nom d'origine : `Gender`)
* **Description :** Sexe biologique du patient (*male* / *female*). Médicalement, ce champ est crucial car la réponse métabolique et les dosages de médicaments peuvent varier selon les profils hormonaux et la composition corporelle.

### 3. `Age` (Nom d'origine : `Age`)
* **Description :** Tranche d'âge du patient regroupée par décennie (ex: 60-69 ans). Ce champ est capital car les patients seniors (plus de 70 ans) ont une fragilité vasculaire accrue et une sensibilité prononcée aux anticoagulants, augmentant le risque d'hémorragie.

### 4. `Taille_cm` (Nom d'origine : `Height (cm)`)
* **Description :** Taille du patient mesurée en centimètres. Utilisée en médecine clinique avec le poids pour calculer l'Indice de Masse Corporelle (IMC) et le volume de distribution des fluides.

### 5. `Poids_kg` (Nom d'origine : `Weight (kg)`)
* **Description :** Poids du patient mesuré en kilogrammes. C'est un indicateur anthropométrique clé : plus le poids est élevé, plus le volume sanguin est grand, ce qui nécessite souvent une dose ajustée de Warfarine.

### 6. `Race` (Nom d'origine : `Race (Reported)`)
* **Description :** Origine ethnique déclarée du patient (Asiatique, Africain, Caucasien). Les études cliniques mondiales démontrent que l'ethnie influence directement le patrimoine pharmacogénétique (les patients asiatiques nécessitent généralement des doses plus faibles).

### 7. `Genotype_CYP2C9` (Nom d'origine : `Cyp2C9 genotypes`)
* **Description :** Gène responsable de la production de l'enzyme hépatique qui **métabolise et élimine la Warfarine**. Une mutation sur ce gène ralentit l'élimination du médicament, provoquant une accumulation toxique et un risque d'hémorragie si la dose n'est pas réduite.

### 8. `Genotype_VKORC1` (Nom d'origine : `VKORC1 -1639 consensus`)
* **Description :** Gène codant pour la cible de la Warfarine (sensibilité à la Vitamine K). Ce biomarqueur pharmacogénétique permet à SyntraCare de savoir à l'avance si un patient est hypersensible ou résistant à la molécule avant la première prise.

### 9. `Target_INR` (Nom d'origine : `Target INR`)
* **Description :** Objectif cible d'INR prescrit par le médecin (généralement fixé à la valeur idéale de **2.5**). C'est la valeur de référence autour de laquelle se calcule la zone de stabilité standard (entre 2.0 et 3.0).

### 10. `Valeur_INR_Actuelle` (Nom d'origine : `INR on Reported Therapeutic Dose of Warfarin`)
* **Description :** Résultat actuel de l'INR mesuré en laboratoire. C'est l'indicateur d'activité principal de l'application permettant de surveiller le niveau de coagulation en temps réel.

### 11. `Dose_Warfarine_mg` (Nom d'origine : `Therapeutic Dose of Warfarin`)
* **Description :** Dose thérapeutique hebdomadaire de Warfarine actuellement consommée par le patient, exprimée en milligrammes par semaine (**mg/week**).

---

## 🧠 2. Indicateurs Intelligents (Champs Calculés / Règles Métiers)

Ces colonnes ont été générées via notre script Python pour matérialiser la **couche d'intelligence et d'aide à la décision** de l'application SyntraCare :

### 12. `Score_Risque_Patient`
* **Description :** Mesure la distance absolue entre l'INR réel et la cible thérapeutique prescrite :
$$\text{écart} = |INR - Target|$$
* **Codes Couleur & Valeurs :**
  * 🟢 `Risque Faible` : Patient stable, situé dans la zone de sécurité.
  * 🟡 `Risque Modéré` : Déviation naissante, le patient approche des seuils limites.
  * 🔴 `Risque Élevé` : Écart critique par rapport à la zone thérapeutique.

### 13. `Tendance_Risque`
* **Description :** Indicateur de diagnostic qualitatif déterminant la **nature exacte du danger** (analyse du signe de l'écart) pour orienter la réponse médicale d'urgence.
* **Codes Couleur & Valeurs :**
  * 🔴 `Risque d'Hémorragie` : Sang excessivement fluide (danger de saignement interne).
  * 🔵 `Risque de Thrombose` : Sang trop épais (danger de formation de caillot et d'AVC).
  * 🟢 `Zone Stable` : Profil d'INR parfaitement équilibré.

### 14. `Evaluation_Dosage`
* **Description :** Outil de **soutien à la prescription médicale**. Évalue la pertinence de la dose actuelle face aux normes internationales (INR cible entre 2.0 et 3.0) et suggère une action corrective.
* **Codes Couleur & Valeurs :**
  * 🔴 `Surdosage` : Dose trop forte pour l'organisme du patient (action : diminuer la dose).
  * 🔵 `Sous-dosage` : Dose insuffisante pour protéger le patient (action : augmenter la dose).
  * 🟢 `Dose Optimale` : Posologie parfaitement équilibrée.

### 15. `Niveau_Urgence`
* **Description :** Algorithme de **triage médical dynamique** combinant la gravité de l'écart d'INR et la vulnérabilité démographique (Profils Seniors de plus de 70 ans).
* **Codes Couleur & Valeurs :**
  * 🔴 `1 - Urgence Critique` : Alerte critique vitale (affichée en rouge vif sur Power BI pour un contact médical immédiat).
  * 🟡 `2 - Attention` : Patient nécessitant un ajustement thérapeutique à court terme.
  * 🟢 `3 - Routine` : Patient stable, suivi standard planifié.