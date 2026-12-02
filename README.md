# Selftrail — site de présentation

Page web statique (HTML/CSS/JS inline, un seul fichier `index.html`) qui présente **Selftrail**, l'application de journal de voyage auto-hébergée. Elle reprend la charte graphique de l'application (Plus Jakarta Sans, Playfair Display, Caveat).

## Contenu

- `index.html` : page unique (hero, fonctionnalités, visite guidée, polices du PDF, installation, technologies).
- `assets/` : `icon.png` (512 px, icône Apple) et `favicon.png` (64 px), dérivées de l'icône de l'application.

## Test en local

```bash
python3 -m http.server 8080
```

Puis ouvrir http://localhost:8080.

## Publication GitHub Pages

Le fichier étant à la racine, utiliser Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.

## Lien

Code de l'application : https://github.com/Zoxtac/Selftrail
