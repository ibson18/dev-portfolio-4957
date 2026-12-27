# dev-portfolio-4957

Portfolio minimaliste de développeur **Java / Python / Android** — site statique
sans étape de build (HTML5, CSS3 moderne, JavaScript vanilla).

## Fonctionnalités

- 🗂️ **Section projets filtrables** — Tous / Java / Python / Android (`data-cat` + `data-filter`)
- 🧩 **Compétences et liens sociaux** — chips par domaine, boutons GitHub / LinkedIn / e-mail
- 🌗 **Thème sombre / clair** — persisté dans `localStorage`, respecte `prefers-color-scheme`
- ✨ **Animations d'apparition** au défilement (`IntersectionObserver`, désactivées si `prefers-reduced-motion`)
- 📱 **Responsive** et très léger (aucune dépendance)
- 🚀 **Déploiement automatique sur GitHub Pages** à chaque push sur `main`

## Arborescence

```
dev-portfolio-4957/
├── .github/
│   └── workflows/
│       └── deploy.yml      # Déploiement GitHub Pages
├── css/
│   └── style.css           # Variables CSS, thèmes, responsive
├── js/
│   └── app.js              # Thème, filtres, animations
├── index.html
└── README.md
```

## Lancer en local

Ouvrez simplement `index.html` dans un navigateur, ou servez le dossier :

```bash
npx serve .
```

## Personnalisation

| Quoi                     | Où                                                                    |
| ------------------------ | --------------------------------------------------------------------- |
| Nom, titre, accroche     | `<header>` et section `.hero` dans `index.html`                       |
| Projets                  | cartes `<article class="project-card" data-cat="…">` dans `index.html` |
| Liens GitHub / LinkedIn  | remplacez `votre-compte` / `votre-profil` dans `index.html`           |
| E-mail                   | liens `mailto:` dans `index.html`                                     |
| Couleurs / thème         | variables CSS en haut de `css/style.css`                              |

## Déploiement GitHub Pages

Le workflow `.github/workflows/deploy.yml` publie le site à chaque push sur `main`.

1. Créez le dépôt et poussez le code.
2. Dans **Settings → Pages**, choisissez **Source : GitHub Actions**.
3. Le site est disponible sur `https://<votre-compte>.github.io/dev-portfolio-4957/`.

## Sécurité

Aucun secret, token ou clé API n'est présent dans ce dépôt.

## Licence

MIT — libre d'utilisation et de modification.
