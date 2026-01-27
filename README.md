# Fashion Trend Intelligence - Segmentation Vestimentaire

Projet de segmentation vestimentaire utilisant le modèle SegFormer via l'API Hugging Face.

## Prérequis

- Python 3.10 ou supérieur
- Git
- Un compte [Hugging Face](https://huggingface.co/join)

## Installation

### 1. Cloner le projet

```bash
git clone git@github.com:Formation-AI-Engineer/requetez-services-IA.git
cd requetez-services-IA
```

### 2. Installer uv (gestionnaire d'environnement Python)

```bash
# Linux/Mac
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 3. Installer les dépendances

```bash
uv sync
```

Cette commande crée automatiquement l'environnement virtuel et installe toutes les dépendances.

### 4. Configurer le token Hugging Face

1. Créez un token sur [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)
2. Copiez le fichier d'exemple et ajoutez votre token :

```bash
cp .env.example .env
```

3. Éditez le fichier `.env` et remplacez `hf_votre_token_ici` par votre token.

## Utilisation

### Lancer Jupyter Notebook

```bash
uv run jupyter notebook
```

Puis ouvrez le fichier `notebook/huggingface_api_cloth_seg.ipynb`.

## Structure du projet

```
.
├── data/                    # Données de test
│   └── top_influenceurs_2024/
│       ├── IMG/             # 50 images d'influenceurs
│       └── Mask/            # 50 masques de segmentation (ground truth)
├── notebook/                # Notebooks Jupyter
│   └── huggingface_api_cloth_seg.ipynb
├── outputs/                 # Résultats et visualisations
├── src/                     # Scripts Python
├── .env.example             # Template pour le token API
├── pyproject.toml           # Configuration et dépendances
└── uv.lock                  # Versions verrouillées des dépendances
```

## Données

Le dossier `data/` contient :
- **IMG/** : 50 images de test (photos d'influenceurs mode)
- **Mask/** : 50 masques de segmentation annotés manuellement (ground truth pour évaluer le modèle)

## Modèle utilisé

- [SegFormer B3 Clothes](https://huggingface.co/mattmdjaga/segformer_b3_clothes) - Modèle de segmentation vestimentaire pré-entraîné

## Ressources

- [Documentation uv](https://docs.astral.sh/uv/)
- [API Inference Hugging Face](https://huggingface.co/docs/api-inference)
- [Cours OpenClassrooms - Gérer son environnement Python avec uv](https://openclassrooms.com/fr/courses/8445356-gerez-votre-environnement-python-avec-uv)
