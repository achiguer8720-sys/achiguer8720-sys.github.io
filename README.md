# CV Personnel Interactif — [Ton Prénom Nom]

> Projet Web 2 — Licence L2 Informatique — FSSMUCA, UCA Marrakech

🌐 **URL en ligne :** https://tonusername.github.io

---

## Technologies utilisées

| Technologie | Usage |
|-------------|-------|
| HTML5 / CSS3 | Structure, layout Grid/Flexbox, design, responsive |
| jQuery 3.7 | Animations barres compétences, accordion formation, scroll actif |
| React 18 | Composants `<ProjectCard />` et `<ContactForm />` avec validation |
| GitHub Pages | Hébergement et déploiement continu |

---

## Structure du projet

```
tonusername.github.io/
└── index.html       # Tout-en-un : HTML + CSS + jQuery + React (JSX via Babel)
```

> Le projet est volontairement en un seul fichier pour simplifier le déploiement sur GitHub Pages sans build tool.

---

## Fonctionnalités

### jQuery
- **Barres de compétences** : animation au scroll (`animate()`) quand la section devient visible
- **Accordion Formation** : `slideDown()` / `slideUp()` au clic
- **Navigation active** : classe `.active` mise à jour dynamiquement au scroll
- **Apparition douce** : `fadeIn` au chargement de la page

### React
- **`<ProjectCard />`** : composant fonctionnel avec état hover, props (titre, description, techs, liens)
- **`<ContactForm />`** : formulaire complet avec état contrôlé, validation des champs, message de confirmation

---

## Déploiement GitHub Pages

### Étape 1 — Créer le dépôt
Créer un dépôt public nommé exactement `tonusername.github.io`

### Étape 2 — Pousser le projet
```bash
git init
git add .
git commit -m "init: cv project"
git remote add origin https://github.com/tonusername/tonusername.github.io.git
git push -u origin main
```

### Étape 3 — Activer GitHub Pages
- Settings → Pages → Source : `main`, dossier `/root`
- Sauvegarder

### Étape 4 — Accéder
Attendre 2-3 minutes puis visiter : `https://tonusername.github.io`

---

## Personnalisation

Ouvrir `index.html` et chercher les balises `[...]` à remplacer :

- `[Prénom]` et `[Nom]` → ton nom
- `[Ton Lycée]` → nom de ton lycée
- `tonemail@gmail.com` → ton email
- `tonusername` → ton GitHub username
- La photo : remplacer le bloc `.hero-photo-placeholder` par `<img class="hero-photo" src="photo.jpg" alt="...">`
- `projetsData` → mettre tes vrais projets

---

## Auteur

**[Prénom Nom]** — Étudiant L2 Informatique, FSSMUCA, Marrakech  
📧 tonemail@gmail.com | 🐙 github.com/tonusername
