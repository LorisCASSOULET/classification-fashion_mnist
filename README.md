# Classification d'Images de Vêtements (Fashion-MNIST)

Ce projet a pour objectif de développer et comparer différentes architectures de réseaux de neurones (Deep Learning) pour la classification automatique d'images de vêtements à partir du dataset **Fashion-MNIST**.

Le projet met en concurrence une approche classique par réseaux denses (MLP) et une approche par réseaux convolutionnels (CNN).

## 👕 Aperçu du Dataset
Le jeu de données **Fashion-MNIST** remplace le MNIST classique par des articles de mode.
* **Entrées :** Images en niveaux de gris de 28x28 pixels (784 caractéristiques une fois aplaties).
* **Classes :** 10 catégories (T-shirt, pantalon, pull, robe, manteau, sandale, chemise, basket, sac, bottine).
* **Volume :** 60 000 images d'entraînement, 10 000 images de test.

## 1. Analyse Exploratoire des Données

Avant la modélisation, une étude de la structure des données a été réalisée pour évaluer la faisabilité de la classification.

### Réduction de dimension (ACP & ALD)
Nous avons projeté les vecteurs d'images (taille 784) dans des espaces réduits (3 dimensions) et visualisé les résultats via des **Pairplots** :

* **ACP (Analyse en Composantes Principales) :** Cette approche non supervisée montre un nuage de points très compact où les classes se chevauchent massivement. Elle conserve la variance globale (contraste/luminosité) mais échoue à séparer les types de vêtements sur les premiers axes.
* **ALD (Analyse Linéaire Discriminante) :** Cette approche supervisée révèle des grappes (clusters) bien distinctes. Elle maximise la distance inter-classe, prouvant que les données contiennent l'information nécessaire pour être discriminées mathématiquement.

## 2. Modélisation : Réseau Dense (MLP)

Une première approche "baseline" utilisant un réseau de neurones dense (Fully Connected).

* **Architecture :** Couche d'entrée (Flatten) suivie de 2 couches cachées avec activation `ReLU`.
* **Prévention du sur-apprentissage :** Utilisation potentielle de Dropout ou de régularisation.
* **Limites :** Ce modèle traite l'image comme un vecteur plat, perdant l'information spatiale (voisinage des pixels). Il est sensible aux translations et déformations.

## 3. Modélisation : Réseau Convolutionnel (CNN)

Pour pallier les limites du MLP, une architecture **CNN (Convolutional Neural Network)** a été implémentée, inspirée du célèbre **LeNet-5**.

* **Architecture :**
    * Couches de Convolution (`Conv2D`) pour l'extraction de caractéristiques (formes, textures).
    * Couches de Pooling (`MaxPooling2D`) pour réduire la dimensionnalité et apporter une invariance spatiale.
    * Partie Dense finale pour la classification (Softmax).
* **Avantages :** Capable de reconnaître un motif (ex: une manche, une semelle) peu importe sa position dans l'image.

## 4. Résultats et Conclusion

L'évaluation comparative met en évidence une nette supériorité du Réseau Convolutionnel (CNN) sur le Réseau Dense (MLP). Là où le MLP plafonne rapidement en raison de sa vision "aplatie" de l'image qui ignore les relations spatiales entre les pixels, le CNN parvient à généraliser efficacement grâce à l'extraction de caractéristiques locales (textures, formes). L'analyse des matrices de confusion révèle que les erreurs restantes se concentrent principalement sur des classes visuellement très proches, telles que les chemises, t-shirts et manteaux, mais le CNN réduit drastiquement ces ambiguïtés par rapport au modèle dense.

En conclusion, ces résultats valident les hypothèses posées lors de l'analyse exploratoire : bien que la projection ACP ait montré un chevauchement complexe des données brutes, l'analyse ALD avait démontré leur séparabilité mathématique. Le CNN s'impose donc comme l'architecture la plus adaptée pour exploiter cette séparabilité, car il est le seul capable de comprendre la structure topologique des images pour distinguer des motifs vestimentaires subtils.
