https://www.linkedin.com/in/heritiana-fanantenana-ramahefason-826316358?utm_source=share_via&utm_content=profile&utm_medium=member_android
# 🎨 Portfolio — Version Sans JavaScript (100 % HTML + CSS)

> Site personnel de **RAMAHEFASON Heritiana Fanantenana**, développeur full-stack.
> Version **totalement dépourvue de JavaScript** : pas une seule ligne de JS,
> même pas une balise `<script>`. Toutes les interactions sont en **CSS pur**.

---

## ✨ Le site fonctionne sans JavaScript

| Fonctionnalité | Comment c'est fait (sans JS) |
|---|---|
| 🍔 **Menu mobile** | Lien `<a href="#menu">` + pseudo-classe `:target` : le panneau glisse quand `#menu` est ciblé |
| 🌙 **Thème clair / sombre** | Case à cocher `<input type="checkbox">` + sélecteur moderne `:has()` |
| 🔍 **Filtres de projets** | 4 boutons radio + `:has()` / `~` : le radio coché masque les cartes des autres catégories |
| 🧭 **Lien de navigation actif** | Section `:target` + `:has()` : le lien de la section consultée se souligne |
| 📊 **Barres de compétences** | Variable CSS `--level` par carte, animée avec `@keyframes grow` |
| 🎬 **Animations d'apparition** | `animation-timeline: view()` (CSS pur, au défilement) |
| 🔢 **Statistiques** | Valeurs fixes affichées directement dans le HTML |
| 📝 **Validation du formulaire** | Validation native du navigateur (`required`, `type="email"`, `minlength`) + `:user-invalid` / `:user-valid` |
| ⬆️ **Retour en haut** | Simple lien d'ancre `<a href="#accueil">` |

> 💡 **Pourquoi sans JavaScript ?** Un site plus rapide, plus sûr, plus simple à maintenir,
> qui fonctionne même si l'utilisateur a désactivé le JS. C'est un excellent exercice
> de maîtrise du CSS moderne.

---

## 🛠️ Technologies utilisées

- **HTML5** — structure sémantique
- **CSS3** — variables, Flexbox, Grid, `:has()`, `:target`, `:user-invalid`, `@keyframes`, `animation-timeline`
- **Aucun JavaScript** — zéro `<script>`, zéro attribut `onclick`

## 📁 Structure du projet

```
portfolio-sans-js/
├── index.html                              ← page complète (aucun <script>)
├── css/
│   └── style.css                           ← tout le design + toutes les interactions
├── assets/
│   ├── IMG-20261024-WA7725.jpg             ← photo de profil
│   └── cv.pdf                              ← CV téléchargeable
├── docs/
│   ├── Guide-conception-portfolio.pdf      ← guide de conception de A à Z
│   └── Questions-Reponses-Portfolio.pdf    ← 144 questions-réponses (soutenance)
└── README.md
```

## 🚀 Voir le site

**Option 1** — Double-cliquez sur `index.html` : il s'ouvre dans votre navigateur.

**Option 2** — Serveur local :

```bash
python -m http.server 8100
# puis ouvrez http://localhost:8100
```

## ✏️ Personnaliser

| Élément | Où le modifier |
|---|---|
| Nom, métier, textes | `index.html` → repères `<!-- MODIFIEZ ICI -->` |
| Chiffres des statistiques | `index.html` → `<span class="stat-number">` |
| Niveau d'une compétence | `index.html` → `style="--level: 95"` sur `.skill-card` (le texte du % aussi) |
| Ajouter un projet | Copier un `<article class="project-card" data-category="web|app|ui">` |
| Couleurs | `css/style.css` → variables dans `:root` |
| CV | Remplacer `assets/cv.pdf` |
| Photo | Remplacer `assets/IMG-20261024-WA7725.jpg` |

## 📤 Mettre en ligne

1. **GitHub Pages** — pousser le dossier dans votre dépôt `Fanantenana-portfolio`, activer *Pages*.
2. **Netlify Drop** — glisser-déposer le dossier sur https://app.netlify.com/drop
3. **Vercel** — importer le dossier.

## ⚠️ Limitations (assumées)

- **Formulaire de contact** : sans JavaScript ni serveur, il ouvre votre logiciel de messagerie
  (`mailto:`). Pour un envoi automatique, un service comme **Formspree** fonctionne avec un simple
  attribut `action` dans le HTML, sans écrire de JavaScript (`<form action="https://formspree.io/f/xxx" method="POST">`).
- **Lien actif** : il est mis à jour au **clic** sur un lien (et non automatiquement au défilement,
  ce qui nécessiterait du JavaScript).
- **Mémorisation du thème** : le choix du thème n'est pas conservé après rechargement
  (`localStorage` est une API JavaScript). Il faudrait du JS pour cela.

## 📄 Licence

Libre d'utilisation pour un usage personnel et professionnel.
