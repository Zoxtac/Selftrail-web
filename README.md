# Selftrail — site de présentation

Page web statique (HTML/CSS/JS inline, un seul fichier `index.html`) qui présente **Selftrail**, l'application de journal de voyage auto-hébergée. Elle reprend la charte graphique de l'application (Plus Jakarta Sans, Playfair Display, Caveat).

## Contenu

- `index.html` : page unique (hero, fonctionnalités, visite guidée, polices du PDF, installation, technologies).
- **Langues** : 🇫🇷 Français (source), 🇬🇧 English, 🇪🇸 Español, 🇩🇪 Deutsch, 🇮🇹 Italiano, 🇵🇹 Português, via un petit drapeau en haut à droite. Le choix est mémorisé (`localStorage`), sinon la langue du navigateur est utilisée. Les traductions sont dans le script de `index.html` (clé = texte français).
- `assets/` : `icon.png` (512 px, icône Apple) et `favicon.png` (64 px), dérivées de l'icône de l'application.

## Version

Version actuelle de Selftrail : **v1.0.3** (pied de page `#appVersion` et commande `git clone --branch` de l'étape 1 d'installation). À mettre à jour avec chaque release de l'application, en même temps que les fonctionnalités présentées.

## Publication GitHub Pages

Le fichier étant à la racine, utiliser Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.

## Lien

Code de l'application : https://github.com/Zoxtac/Selftrail

Site : https://zoxtac.github.io/Selftrail-web/
