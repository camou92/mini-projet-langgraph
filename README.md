# LangGraph Tutorial

Projet d'exploration de LangGraph et LangChain avec un exemple Jupyter Notebook.

## Description

Ce dépôt contient un tutoriel simple pour travailler avec `langgraph`, `langchain`, `langchain-community` et `langchain-ollama`. Le point d'entrée principal est le notebook `langgraph.ipynb`, tandis que `main.py` montre un script Python minimal.

## Fonctionnalités

- Notebook interactif `langgraph.ipynb`
- Installation et usage de LangGraph + LangChain
- Exemples avec un backend Ollama
- Capture d'écran et démonstration visuelle

## Prérequis

- Python 3.13 ou supérieur
- Environnement virtuel recommandé
- Dépendances listées dans `pyproject.toml`

## Installation

1. Créer et activer un environnement virtuel :

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Mettre à jour pip :

```bash
python -m pip install --upgrade pip
```

3. Installer les dépendances :

```bash
python -m pip install ipykernel langchain langchain-community langchain-ollama langgraph python-dotenv
```

## Utilisation

- Ouvrir et exécuter le notebook :

```bash
jupyter notebook langgraph.ipynb
```

- Exécuter le script Python simple :

```bash
python main.py
```

## Structure du projet

- `langgraph.ipynb` : notebook principal du tutoriel
- `main.py` : script d'exemple minimal
- `pyproject.toml` : métadonnées du projet et dépendances
- `README.md` : documentation du projet
- `scrennshots/` : captures d'écran du projet

## Captures d'écran

Les images sont insérées dans l'ordre du dossier `scrennshots` :

1. 00.png
2. 01.png
3. 02.png

### Aperçu visuel

![Screenshot 00](scrennshots/00.png)

![Screenshot 01](scrennshots/01.png)

![Screenshot 02](scrennshots/02.png)

## Notes

- Si vous utilisez un backend Ollama ou des API externes, créez un fichier `.env` avec les clés appropriées.
- Ajustez les dépendances et le notebook selon votre configuration et votre modèle.
# mini-projet-langgraph
