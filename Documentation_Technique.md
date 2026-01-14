# Documentation Technique : Segmentation Vidéo Haute Performance

Ce document fournit une vue d'ensemble technique du système de suppression d'arrière-plan vidéo utilisant l'architecture DeepLabV3+.

## 1. Architecture du Système

Le système repose sur une approche de segmentation sémantique image par image.

### Pipeline de traitement :
1.  **Extraction** : Lecture de la vidéo source via OpenCV.
2.  **Pré-traitement** : 
    - Redimensionner chaque image à 512x512 pixels (requis par le modèle).
    - Normalisation des pixels (division par 255.0).
    - Ajout d'une dimension de batch.
3.  **Inférence** : Le modèle DeepLabV3+ génère une carte de probabilité (masque) de la même taille que l'entrée.
4.  **Post-traitement** :
    - Redimensionner le masque à la taille originale de la vidéo.
    - Binarisation du masque (seuil à 0.5).
5.  **Composition** :
    - Multiplication de l'image originale par le masque pour isoler le sujet.
    - Création d'un arrière-plan synthétique.
    - Addition des deux composants pour l'image finale.
6.  **Encodage** : Écriture de la frame finale dans un fichier `.avi` utilisant le codec MJPG.

## 2. Modèle et Entraînement

### DeepLabV3+
- **Type** : Réseau de neurones convolutifs (CNN) encodeur-décodeur.
- **Caractéristique clé** : Utilisation du module "Atrous Spatial Pyramid Pooling" (ASPP) pour capturer les objets à plusieurs échelles de manière robuste.
- **Entraînement** : Le modèle a été entraîné sur un jeu de données de segmentation humaine (Person Segmentation).

### Métriques d'Évaluation
- **Coefficient de Dice** : Mesure le chevauchement entre la prédiction et la vérité terrain. Formule : `2 * |A ∩ B| / (|A| + |B|)`.
- **IoU (Intersection sur Union)** : Fournit une mesure de la précision de localisation.

## 3. Spécifications Techniques

- **Frameworks** : TensorFlow 2.x, Keras (tf-keras pour la compatibilité).
- **Entrée supportée** : Formats standards supportés par OpenCV (MP4, AVI, MOV).
- **Résolution d'inférence** : 512x512 (fixe).
- **Sortie** : Format AVI (Codec MJPG) pour une compatibilité maximale sans perte importante.

## 4. Guide de Maintenance et Optimisation

### Améliorations possibles
- **Accélération matérielle** : Utiliser CUDA/GPU pour réduire le temps de traitement de ~300ms/frame à ~30ms/frame.
- **Lissage Temporel** : Appliquer un filtre de Kalman ou une moyenne mobile sur les masques successifs pour réduire le scintillement (flicker).
- **Refinement de bord** : Utiliser un algorithme de "Matte Refinement" pour les détails fins comme les cheveux.

### Dépannage
- **Erreur de chargement du modèle** : Assurez-vous d'utiliser `tf-keras` car le modèle `h5` utilise des structures Keras 2 qui ne sont pas toujours compatibles nativement avec Keras 3 (TensorFlow 2.16+).
