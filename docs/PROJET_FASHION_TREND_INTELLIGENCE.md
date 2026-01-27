# Projet Fashion Trend Intelligence

## Contexte

**Client :** ModeTrends
**Responsable :** Sophia, Directrice IA
**Fonctionnalité assignée :** Segmentation vestimentaire

---

## Objectif global du projet

Concevoir, développer et déployer un système d'analyse avec trois fonctionnalités :

1. **Segmentation vestimentaire** : Identifier et isoler chaque pièce vestimentaire dans une image
2. **Analyse stylistique** : Classifier les pièces selon leur nature, couleur, texture et style
3. **Agrégation de tendances** : Compiler les données pour identifier les tendances émergentes

> **Note :** Votre mission se concentre sur la **fonctionnalité 1 : Segmentation vestimentaire**

---

## Fichiers fournis

| Fichier | Description |
|---------|-------------|
| `notebook/huggingface_api_cloth_seg.ipynb` | Notebook du précédent Data Scientist à reprendre |
| `Support+de+présentation+ModeTrends.pptx` | Template de présentation pour les résultats |
| `top_influenceurs_2024-20250314T143221Z-001+(1).zip` | Données de test (images annotées) |

---

## Tâches à réaliser

### Tâche 1 : Configuration de l'environnement de développement

**Prérequis :**
- [ ] Avoir un compte GitHub
- [ ] Avoir installé Python (version 3.8 ou supérieure)

**Résultat attendu :**
- Un environnement virtuel Python configuré avec toutes les dépendances nécessaires

**Actions à réaliser :**
- [ ] Créer un nouveau répertoire pour le projet
- [ ] Installer uv : `curl -LsSf https://astral.sh/uv/install.sh | sh`
- [ ] Créer l'environnement virtuel avec uv : `uv sync` (utilise le fichier `pyproject.toml`)
- [ ] Les bibliothèques essentielles sont automatiquement installées :
  - `requests`
  - `pillow`
  - `matplotlib`
  - `numpy`

**Points de vigilance :**
- Vérifier la compatibilité des versions des bibliothèques installées

**Outils :**
- Visual Studio Code ou PyCharm
- Git pour le versionnement
- Terminal pour les commandes Python

---

### Tâche 2 : Configuration du token API Hugging Face

**Prérequis :**
- [ ] Environnement de développement configuré
- [ ] Accès à un compte Hugging Face

**Résultat attendu :**
- Un token API Hugging Face valide

**Actions à réaliser :**
- [ ] Générer un token API sur l'interface web Hugging Face
- [ ] Créer un fichier `.env` pour stocker le token
- [ ] Ajouter `.env` au fichier `.gitignore`
- [ ] Tester la validité du token avec une requête simple

**Points de vigilance :**
- Ne **jamais** coder en dur le token API dans les scripts
- Définir la portée appropriée (lecture seule suffisante)

**Outils :**
- Interface web Hugging Face
- Bibliothèque `python-dotenv`

**Ressources :**
- [Documentation authentification Hugging Face](https://huggingface.co/docs/hub/security-tokens)

---

### Tâche 3 : Préparation des données de test

**Prérequis :**
- [ ] Environnement de développement configuré
- [ ] Fichier zip des données téléchargé

**Résultat attendu :**
- Un dossier local contenant les images et les annotations correspondantes

**Actions à réaliser :**
- [ ] Extraire le fichier `top_influenceurs_2024-20250314T143221Z-001+(1).zip`
- [ ] Placer les assets à la racine du dossier de développement
- [ ] Vérifier l'intégrité des images et annotations

---

### Tâche 4 : Développement du script de segmentation

**Prérequis :**
- [ ] Environnement de développement configuré
- [ ] Token API Hugging Face valide
- [ ] Accès au jeu de données d'images

**Résultats attendus :**
- API configurée pour accès serverless à `segformer_b3_clothes`
- Script Python fonctionnel qui :
  - Envoie des images au modèle via l'API Hugging Face
  - Affiche les résultats de segmentation

**Actions à réaliser :**
- [ ] Reprendre le notebook `huggingface_api_cloth_seg.ipynb`
- [ ] Modifier la clé API avec votre token
- [ ] Faire tourner le modèle sur les images de test
- [ ] Vérifier que la segmentation des pièces vestimentaires est correcte
- [ ] Ajouter des commentaires détaillés pour la maintenance

**Points de vigilance :**
- Gérer les erreurs d'API (timeouts, limites de requêtes)
- Optimiser la taille des images envoyées
- Vérifier la compatibilité du format des images avec l'API

**Outils :**
- Bibliothèque `requests`

**Ressources :**
- [Documentation API Inference Hugging Face](https://huggingface.co/docs/api-inference)
- [Guide segmentation d'images](https://huggingface.co/docs/transformers/tasks/semantic_segmentation)

---

### Tâche 5 : Visualisation et validation des résultats

**Prérequis :**
- [ ] Script de segmentation développé
- [ ] 50 images traitées avec le modèle

**Résultats attendus :**
- Visualisation claire des résultats de segmentation pour chaque image
- Rapport synthétique sur les performances du modèle
- Méthode de validation du modèle :
  - Choix d'une métrique pertinente (IoU, Dice Score, F1 score...)
  - Constitution de jeux d'entraînement, de validation et de test
  - Évaluation du modèle

**Actions à réaliser :**
- [ ] Créer des visualisations côte à côte (image originale vs image segmentée)
- [ ] Utiliser un code couleur cohérent pour les catégories de vêtements
- [ ] Calculer les métriques de performance
- [ ] Rédiger un rapport synthétique

**Ressources :**
- Exemples de visualisations de masques de segmentation

---

### Tâche 6 : Estimation des coûts

**Résultat attendu :**
- Chiffrage approximatif du coût d'utilisation de l'API Hugging Face

**Actions à réaliser :**
- [ ] Évaluer le coût pour **500 000 images sur 30 jours**
- [ ] Documenter les hypothèses de calcul

---

### Tâche 7 : Préparation de la présentation

**Résultat attendu :**
- Support de présentation complété pour l'équipe

**Actions à réaliser :**
- [ ] Utiliser le template `Support+de+présentation+ModeTrends.pptx`
- [ ] Être synthétique et simplifier le discours technique
- [ ] Mettre en avant les résultats clés

---

## Checklist finale

- [ ] Compléter la fiche d'autoévaluation
- [ ] Préparer la discussion avec le mentor
- [ ] Finaliser le support de présentation

---

## Soft skills évalués

- Capacité à **simplifier** le discours technique
- Capacité à **synthétiser** les résultats

---

## Ressources complémentaires

- [Cours OpenClassrooms : Gérez votre environnement Python avec uv](https://openclassrooms.com/fr/courses/8445356-gerez-votre-environnement-python-avec-uv)
- [Documentation uv](https://docs.astral.sh/uv/)
- [Bonnes pratiques gestion des secrets Python](https://blog.gitguardian.com/how-to-handle-secrets-in-python/)
- [Modèle SegFormer-clothes sur Hugging Face](https://huggingface.co/mattmdjaga/segformer_b2_clothes)
