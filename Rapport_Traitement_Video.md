# Rapport de Projet : Suppression Automatique d'Arrière-plan Vidéo

## 1. Introduction et Objectifs du Projet

### Problématique
Dans le domaine de la vision par ordinateur, la segmentation d'instance et de sémantique est une tâche cruciale. Ce projet vise à résoudre le problème de la **suppression automatique de l'arrière-plan** dans les vidéos, spécifiquement pour les humains. Cette technique est largement utilisée dans la visioconférence, la production cinématographique (fond vert numérique) et le marketing de contenu.

### Objectifs
- Utiliser un modèle de Deep Learning pré-entraîné pour segmenter les humains dans chaque image d'une vidéo.
- Extraire le sujet principal (humain) et remplacer l'arrière-plan par une couleur unie ou le rendre transparent (ici, remplacement par un fond rouge ou noir selon le traitement).
- Produire une vidéo finale fluide avec l'arrière-plan supprimé.

## 2. Analyse du Problème et Méthodologie

### Analyse du problème
Le traitement vidéo implique la manipulation d'une séquence d'images. Contrairement au traitement d'images fixes, la cohérence temporelle est importante pour éviter le scintillement des masques. Le défi principal réside dans la précision de la segmentation des contours (cheveux, membres) et la vitesse de traitement.

### Techniques utilisées
- **DeepLabV3+** : Une architecture de réseau de neurones convolutifs (CNN) avancée pour la segmentation sémantique. Elle utilise des convolutions atreuses (atrous convolutions) pour capturer les informations à plusieurs échelles.
- **Image Segmentation** : Processus de classification de chaque pixel de l'image (Humain vs Arrière-plan).
- **Masking** : Application d'un masque binaire à chaque image pour isoler le sujet.
- **OpenCV** : Bibliothèque utilisée pour la lecture de la vidéo, le redimensionnement, la manipulation des pixels et l'écriture de la vidéo finale.
- **TensorFlow** : Framework utilisé pour charger et exécuter le modèle de Deep Learning.

## 3. Analyse des Résultats

### Performances du modèle
- Le modèle DeepLabV3+ offre un excellent équilibre entre précision et rapidité.
- **Métriques** : Le projet utilise le coefficient de Dice et l'Intersection over Union (IoU) pour évaluer la qualité de la segmentation.
- **Observation visuelle** : Le modèle parvient à isoler le sujet avec une bonne précision, bien que des artefacts puissent apparaître au niveau des zones complexes (ex: contours fins).

### Interprétations
Le modèle est particulièrement performant lorsque le contraste entre le sujet et l'arrière-plan est élevé. Les erreurs possibles incluent :
- Mauvaise segmentation dans des conditions de faible éclairage.
- Confusion entre le sujet et des objets ayant des textures similaires à l'arrière-plan.

## 4. Discussion et Pistes d'Amélioration

### Discussion
Le projet démontre l'efficacité des modèles de segmentation modernes pour le traitement vidéo en temps quasi réel. Cependant, le traitement image par image sans prise en compte de l'information temporelle peut parfois causer un léger instabilité.

### Pistes d'amélioration
1. **Cohérence temporelle** : Utiliser des modèles comme RobustVideoMatting (RVM) qui intègrent une dimension temporelle (RNN/Transformers) pour des masques plus stables.
2. **Post-traitement des masques** : Appliquer des filtres de lissage (ex: Gaussian Blur) sur les bords du masque pour un rendu plus naturel.
3. **Optimisation** : Convertir le modèle en TensorFlow Lite ou ONNX pour accélérer l'inférence sur des appareils mobiles ou sans GPU puissant.

## Conclusion
Ce projet a permis de mettre en œuvre une solution robuste de suppression d'arrière-plan utilisant DeepLabV3+. Les résultats sont satisfaisants et ouvrent la voie à des applications plus complexes de réalité augmentée.
