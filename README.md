# Classification d'images par catégorie d'âge

Projet Data Science : à partir de l'image d'une personne, prédire sa catégorie d'âge (**enfant**, **adulte** ou **âgé**) en comparant trois modèles classiques : KNN, arbre de décision et Naive Bayes.

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sarahamdouni/machine-learning/blob/main/notebooks/classification_age_v2.ipynb)

## Structure du dépôt

```
machine-learning/
├── notebooks/
│   └── classification_age_v2.ipynb     # code complet, avec les résultats
├── reports/
│   └── rapport_classification_age.pdf  # rapport du projet
├── requirements.txt                    # bibliothèques Python
└── README.md
```

## Dataset

[Child / Adult / Elderly](https://universe.roboflow.com/kpz2/child-adult-elderly) (Roboflow Universe, version 2, licence CC BY 4.0) : 3 749 images. Chaque personne annotée est découpée et devient un exemple ; 5 395 exemples sont retenus, avec environ 1 800 par classe.

Le dataset n'est pas inclus dans ce dépôt : il faut le télécharger en ZIP depuis Roboflow.

## Méthode

1. **Découpage 70 / 15 / 15** par blocs d'images consécutives, pour limiter la fuite de données entre images voisines d'une même vidéo.
2. **Prétraitement** : filtre médian, redimensionnement en 128 × 128, normalisation.
3. **Caractéristiques** : HOG (formes), histogrammes HSV (couleurs) et LBP (texture), soit 1 972 valeurs par image.
4. **Réduction de dimension** : PCA pour le KNN ; PCA puis LDA pour l'arbre et Naive Bayes.
5. **Réglage des hyperparamètres** sur la validation, puis évaluation finale sur le test.

## Résultats sur le test (714 exemples)

| Modèle | Exactitude | Précision | Rappel | F1 macro |
|---|---|---|---|---|
| **KNN** (k = 17, cosinus) | **0,748** | **0,751** | **0,742** | **0,744** |
| Arbre de décision | 0,703 | 0,718 | 0,687 | 0,684 |
| Naive Bayes | 0,700 | 0,708 | 0,686 | 0,683 |
| Référence (classe majoritaire) | 0,297 | 0,099 | 0,333 | 0,153 |

Les enfants sont bien reconnus ; la confusion principale est entre « âgé » et « adulte ».

**Limite importante** : les images viennent de trois vidéos seulement, et les classes y sont réparties inégalement. Les scores ne garantissent donc pas les mêmes performances sur d'autres photos. L'analyse complète est dans le [rapport](reports/rapport_classification_age.pdf).

## Exécution

**Sur Google Colab** : ouvrez le notebook avec le bouton ci-dessus, exécutez les cellules dans l'ordre et envoyez le ZIP du dataset quand le bouton apparaît.

**Sur votre PC** :

```bash
git clone https://github.com/sarahamdouni/machine-learning.git
cd machine-learning
pip install -r requirements.txt
jupyter notebook notebooks/classification_age_v2.ipynb
```

Indiquez ensuite le chemin du dataset dans la variable `CHEMIN_DATASET`, et ignorez la cellule `drive.mount(...)`, qui ne fonctionne que sur Colab.
