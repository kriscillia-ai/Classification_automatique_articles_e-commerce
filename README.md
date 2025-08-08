# Classification Automatique d'Articles E-commerce : Approche Multimodale

Ce projet vise à automatiser la classification des produits sur une marketplace e-commerce en utilisant une approche multimodale, c'est-à-dire en exploitant à la fois les **images** et les **descriptions textuelles** des articles. L'objectif est de remplacer une tâche manuelle, chronophage et sujette aux erreurs, par un système d'**Intelligence Artificielle (IA)** fiable et efficace.

L'étude combine des techniques de **traitement d'images** et de **traitement du langage naturel (NLP)** pour extraire des caractéristiques pertinentes, entraînant ainsi des modèles de classification robustes. Une attention particulière a été portée à l'**enrichissement des données** via une API externe pour améliorer la précision des prédictions.

---

## 🧠 Algorithmes et Méthodologies Clés

Le projet repose sur une combinaison de méthodes classiques et de **Deep Learning** pour la classification multimodale.

-   **Traitement des Images**
    -   **Transfer Learning** : Utilisation d'un modèle **CNN pré-entraîné (VGG16)** pour l'extraction de caractéristiques visuelles, accélérant ainsi le processus d'apprentissage.
    -   **Classification supervisée** : Entraînement d'un **CNN** pour la classification, avec l'utilisation de la **data augmentation** pour améliorer la généralisation du modèle.

-   **Traitement du Texte**
    -   **Représentation textuelle** : Exploration de diverses techniques comme **Bag-of-Words**, **TF-IDF** et les **Word Embeddings (Word2Vec, BERT)** pour transformer les descriptions textuelles en vecteurs numériques.
    -   **Réduction de dimensions** : Utilisation de la **PCA** et du **t-SNE** pour visualiser les regroupements de produits et évaluer la faisabilité de la classification.

-   **Extraction de données externes**
    -   Intégration de l'**API OpenFoodFacts** pour collecter des informations supplémentaires sur les produits (catégorie, ingrédients, etc.), enrichissant le jeu de données pour une meilleure précision.

---

## ⚙️ Fonctionnalités du Projet

-   **Analyse et Prétraitement des Données** : Nettoyage des textes, transformation des images et analyse exploratoire pour guider le choix des modèles.
-   **Extraction de Caractéristiques Multimodales** : Fusion des caractéristiques visuelles et textuelles en une seule représentation pour une classification plus complète.
-   **Classification Automatique** : Entraînement et évaluation d'un modèle pour prédire la catégorie des articles de manière automatique.
-   **Visualisation des Résultats** : Utilisation de la **PCA** et du **t-SNE** pour visualiser les regroupements d'articles et valider la pertinence de la classification.

---

## 💡 Points Forts du Projet

-   **Approche Multimodale** : La combinaison de la vision par ordinateur et du NLP rend la classification plus robuste.
-   **Modèles Pré-entraînés** : L'utilisation du **Transfer Learning** permet d'obtenir des performances élevées avec un temps d'apprentissage réduit.
-   **Enrichissement des Données** : L'intégration d'une API externe démontre la capacité à enrichir les données pour une meilleure précision.
-   **Applicabilité** : Le modèle peut être adapté à d'autres types de marketplaces et de produits, offrant une solution de gestion évolutive.

---

## 🌍 Applications Potentielles

-   **Marketplaces E-commerce** : Automatisation de la classification des produits pour des plateformes comme Shopify, Amazon, ou eBay.
-   **Systèmes de Recommandation** : Amélioration de la pertinence des suggestions de produits grâce à des catégories plus précises.
-   **Gestion d'Inventaire** : Optimisation du catalogage des produits dans les bases de données d'entreprises.
-   **Analyse Concurrentielle** : Utilisation de l'API OpenFoodFacts pour surveiller les tendances du marché et comparer les produits.
