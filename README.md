# Fashion Trend Intelligence - Segmentation Vestimentaire

Projet de segmentation vestimentaire utilisant le modèle SegFormer via l'API Hugging Face.

## Structure du projet

```
.
├── data/                    # Données de test (images et masques)
├── docs/                    # Documentation du projet
│   ├── PROJET_FASHION_TREND_INTELLIGENCE.md
│   └── Support+de+présentation+ModeTrends.pptx
├── notebook/                # Notebooks Jupyter
├── outputs/                 # Résultats et visualisations
├── src/                     # Scripts Python
├── .env.example             # Template pour les variables d'environnement
├── pyproject.toml           # Configuration du projet et dépendances
└── uv.lock                  # Verrouillage des versions des dépendances
```

## Installation

1. Installer uv (si pas déjà installé) :
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2. Installer les dépendances et créer l'environnement virtuel :
```bash
uv sync
```

3. Configurer le token Hugging Face :
```bash
cp .env.example .env
# Éditer .env avec votre token API
```

## Utilisation

Ouvrir le notebook `notebook/huggingface_api_cloth_seg.ipynb` et suivre les instructions.

## Modèle utilisé

- [SegFormer B3 Clothes](https://huggingface.co/mattmdjaga/segformer_b3_clothes) - Modèle de segmentation vestimentaire
