# Selftrail — site de présentation

Page web statique (HTML/CSS/JS inline, un seul fichier `index.html`) qui présente **Selftrail**, l'application de journal de voyage auto-hébergée (anciennement « Carnets de Voyage »). Elle reprend la charte graphique de l'application (Plus Jakarta Sans, Playfair Display, Caveat).

## Contenu

- `index.html` : page unique (hero, fonctionnalités, visite guidée, polices du PDF, installation, technologies).

## Test en local

```bash
python3 -m http.server 8080
```

Puis ouvrir http://localhost:8080.

## Publication GitHub Pages

Le fichier étant à la racine, utiliser Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.

## Lien

Code de l'application : https://github.com/Zoxtac/Selftrail
