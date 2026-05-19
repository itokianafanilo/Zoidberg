# Zoidberg

Projet d'analyse d'images de radiographies thoraciques pour aider a predire la presence de pneumonie.

## Objectif

Ce projet explore un jeu de donnees de radiographies pulmonaires et entraine un modele de classification pour distinguer les cas `NORMAL` des cas `PNEUMONIA`.

Le travail principal est dans le notebook Jupyter [zoidberg.ipynb](zoidberg.ipynb).

## Donnees

Les images sont stockees localement dans le dossier `chest_Xray/`.

Ce dossier n'est pas versionne dans Git, car il est trop volumineux pour etre pousse sur GitHub. Il est ignore via `.gitignore`.

Structure attendue:

```text
chest_Xray/
  train/
    NORMAL/
    PNEUMONIA/
  test/
    NORMAL/
    PNEUMONIA/
  val/
    NORMAL/
    PNEUMONIA/
```

## Utilisation

1. Recuperer le dataset et le placer dans `chest_Xray/`.
2. Ouvrir `zoidberg.ipynb`.
3. Executer les cellules du notebook pour explorer les donnees, entrainer le modele et evaluer les predictions.

## Remarque

Ce projet est un travail d'apprentissage et d'experimentation. Les predictions du modele ne doivent pas etre utilisees comme diagnostic medical.
