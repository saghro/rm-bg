# Système de Suppression d'Arrière-plan Vidéo Haute Précision

Ce projet implémente une solution de segmentation sémantique pour vidéos basée sur l'architecture **DeepLabV3+**. Il permet d'isoler automatiquement les sujets humains et de remplacer l'arrière-plan de manière fluide.

## 🌟 Caractéristiques
- **Modèle de pointe** : Utilise DeepLabV3+ pour une segmentation précise des contours.
- **Traitement Automatisé** : Gestion de bout en bout du pipeline vidéo (découpage en frames, masquage, reconstruction).
- **Consolidation Jupyter** : Tout le projet est contenu dans un unique notebook pour une facilité d'utilisation et de démonstration.
- **Visualisation Intégrée** : Permet de voir les résultats directement après le traitement.

## 🚀 Installation

### Prérequis
- Python 3.8 ou supérieur
- Pip (gestionnaire de paquets)

### Installation des dépendances
Utilisez le fichier `requirements.txt` pour installer tout le nécessaire :
```bash
pip install -r requirements.txt
```

## 📖 Utilisation

Le projet a été simplifié au maximum pour fonctionner via un Notebook Jupyter unique :

1. Ouvrez le fichier `video_segmentation_finale.ipynb`.
2. Assurez-vous que le fichier `model.h5` est présent dans le répertoire racine.
3. Exécutez toutes les cellules du notebook.
4. La vidéo résultante sera générée dans le dossier `processed_videos/`.

## 📂 Structure du Projet
- `video_segmentation_finale.ipynb` : Le cœur du projet (code, métriques, exécution).
- `model.h5` : Le modèle entraîné (points de poids).
- `videos/` : Dossier contenant les vidéos sources.
- `processed_videos/` : Dossier où sont enregistrés les résultats.
- `requirements.txt` : Liste des bibliothèques nécessaires.

## 📊 Analyse des Performances
Le système utilise le **Coefficient de Dice** pour mesurer la similarité entre le masque prédit et la vérité terrain, garantissant une segmentation de haute qualité adaptée aux besoins professionnels.
