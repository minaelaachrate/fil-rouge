# 🛠️ Guide Méthodologique de Bout en Bout : Projet SyntraCare

---

## 📈 Étape 1 : Acquisition & Contexte des Données (Data Sourcing)

* **Source des données :** Base de données internationale et réelle de l'**IWPC** (*International Warfarin Pharmacogenetics Consortium*), hébergée sur la plateforme scientifique **PharmGKB**.
* **Validation scientifique :** Algorithme basé sur l'étude clinique officielle publiée dans le *New England Journal of Medicine* ($N. Engl. J. Med. 2009; 360:753-764$).
* **Objectif médical :** Prédire la dose initiale de Warfarine (anticoagulant) et surveiller la stabilité de la fluidité sanguine (INR) pour éviter les accidents vasculaires (AVC / caillots) ou les hémorragies majeures.

---

## 🧼 Étape 2 : Nettoyage & Qualité des Données (Data Cleaning)

Avant toute analyse, un prétraitement rigoureux sous Python (`pandas`) est appliqué pour garantir la qualité des données (*Data Quality*) :

* **Gestion des valeurs manquantes :** Identification et élimination systématique des lignes contenant la chaîne de caractères `'NA'` dans les deux variables clés indispensables au suivi médical :
    * `INR on Reported Therapeutic Dose of Warfarin`
    * `Therapeutic Dose of Warfarin`
* **Standardisation des types :** Conversion des mesures brutes textuelles en variables numériques de type Flottant (`float`) pour permettre les calculs algorithmiques :
    * *Taille, Poids, INR, Dose* $\rightarrow$ `float64`

---

## 🧠 Étape 3 : Modélisation & Enrichissement (Feature Engineering & Règles Métiers)

Cette étape injecte la **couche d'intelligence** exigée par le cahier des charges du projet. Des fonctions Python calculent 4 nouveaux indicateurs décisionnels basés sur les protocoles médicaux réels.

### 1. `Score_Risque_Patient` (Niveau de Risque Global)
Calculé à partir de l'écart absolu entre l'INR réel et l'objectif cible :

$$\text{écart} = |INR - Target|$$

| Condition Clinique | Statut Généré | Signification Métier |
| :--- | :--- | :--- |
| $\text{Écart} < 0.4$ | `Risque Faible` | Patient dans la zone de sécurité et stable. |
| $0.4 \le \text{Écart} \le 1.0$ | `Risque Modéré` | Déviation légère, vigilance recommandée. |
| $\text{Écart} > 1.0$ | `Risque Élevé` | Danger imminent d'accident vasculaire. |

### 2. `Tendance_Risque` (Orientation Clinique)
Analyse directionnelle (signe de l'écart) pour orienter immédiatement le traitement d'urgence :

* **Si** $INR > \text{Target} + 0.4 \rightarrow$ **`Risque d'Hémorragie`** *(Sang trop fluide, risque de saignement interne).*
* **Si** $INR < \text{Target} - 0.4 \rightarrow$ **`Risque de Thrombose`** *(Sang trop épais, risque de formation de caillots).*
* **Sinon** $\rightarrow$ **`Zone Stable`**

### 3. `Evaluation_Dosage` (Soutien à la Prescription)
Évaluation de l'efficacité de la dose de Warfarine par rapport aux normes internationales (cible thérapeutique comprise entre $2.0$ et $3.0$) :

* **Si** $INR > 3.0 \rightarrow$ **`Surdosage`** *(La dose hebdomadaire est trop forte, elle doit être diminuée).*
* **Si** $INR < 2.0 \rightarrow$ **`Sous-dosage`** *(La dose hebdomadaire est trop faible, elle doit être augmentée).*
* **Si** $2.0 \le INR \le 3.0 \rightarrow$ **`Dose Optimale`** *(Le traitement actuel est parfaitement adapté).*

### 4. `Niveau_Urgence` (Algorithme de Tri Médical / Triage)
Système de priorisation dynamique croisant la gravité de la déviation de l'INR et la vulnérabilité démographique (Profils Seniors / Âge avancé) :

```python
# Logique de l'algorithme de tri
IF (Ecart > 1.2) OR (Age contient "70" ou "80" ET Ecart > 0.8):
    return "1 - Urgence Critique (Appel Immédiat)"
ELIF (Ecart > 0.4):
    return "2 - Attention (Suivi Recommandé)"
ELSE:
    return "3 - Routine (Patient Stable)"