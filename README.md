# projet_2_orders_clean
# 🛒 Projet 2 : Nettoyage Avancé de Données E-commerce (Maroc)

## 1. 🎯 Objectif du projet
Ce projet vise à consolider les méthodes d'organisation de fichiers et d'analyse des erreurs, mais cette fois de manière **plus approfondie et plus réaliste** sur des données de commandes e-commerce.

## 2. 📂 Structure des fichiers
- **Fichier brut à nettoyer :** `morocco_ecommerce.xlsx`
- **Code utilisé pour le nettoyage :** `d_analyse_2.ipynb`
- **Fichier final nettoyé :** `order_data_clean.xlsx`

## 3. 🛠️ Étapes de réalisation

1. **Téléchargement :** Télécharger le fichier `morocco_ecommerce.xlsx`.
2. **Importation :** Charger le fichier dans votre espace de travail, soit via **VS Code**, soit directement sur **Jupyter Notebook**.
3. **Exploration (EDA) :** Explorer les données (*Exploratory Data Analysis*) afin de repérer les anomalies, les doublons, les valeurs manquantes et les incohérences à corriger.
4. **Stratégie de traitement des valeurs manquantes :** Déterminer avec précision :
   - les données à **supprimer**,
   - celles à remplacer par la **moyenne** (ou médiane),
   - et celles à remplacer par une valeur par défaut comme **`Unknown`** afin d'éviter la perte d'informations importantes.
5. **Nettoyage :** Appliquer les corrections et nettoyer l'ensemble du jeu de données.
6. **Exportation :** Exporter le fichier nettoyé au format **Excel** (`order_data_clean.xlsx`).
