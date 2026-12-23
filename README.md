# Plant
Maladies des plantes : trois CNN comparés sur PlantVillage
Classification de photos de feuilles en 15 classes (tomate, pomme de terre, poivron), avec TensorFlow / Keras.

Tout le projet est dans plantvillage_cnn.ipynb : tableaux des poids, courbes, comparaison et conclusion. Les résultats sont déjà affichés, il n'y a rien à exécuter pour les lire.

Résultats sur le test (3 333 images)
Modèle	Exactitude	F1 macro	Erreurs
1. CNN from scratch	94,0 %	91,7 %	201
2. Fine-tuning (EfficientNetB2, bloc 7)	92,7 %	91,0 %	242
3. Fine-tuning avancé (EfficientNetB2, blocs 5 à 7)	97,8 %	97,6 %	73
Données
22 787 images de spMohanty/PlantVillage-Dataset, redimensionnées en 128 × 128 pixels.

Répartition : 70 % entraînement, 15 % validation, 15 % test. Les photos d'une même feuille restent dans le même ensemble quand le jeu de données permet de les identifier.

Limites
Les photos sont prises sur un fond uni : les scores seront probablement plus bas dans un champ.
Chaque modèle a été entraîné une seule fois.
Les poids entraînés ne sont pas dans ce dépôt : sans eux, exécuter le notebook relance l'entraînement.
