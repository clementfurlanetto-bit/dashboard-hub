# 🏠 Dashboard Hub – Guide de déploiement

## Structure du repo

```
dashboard-hub/
├── index.html              ← Le portail (fichier unique, tout est dedans)
├── dashboards/             ← Tes fichiers HTML de dashboards
│   ├── aap-ess-2026.html
│   ├── aap-isr-2025.html
│   ├── geva-suivi.html
│   ├── innovation-ruralite.html
│   ├── vivatech-2026.html
│   └── geit-bilan-2025.html
└── README.md
```

## Déploiement sur GitHub Pages (5 minutes)

### 1. Créer le repo

Va sur [github.com/new](https://github.com/new) et crée un repo (par ex. `dashboard-hub`). Tu peux le mettre en **privé** si tu veux.

### 2. Pousser les fichiers

```bash
# Dans ton dossier local
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TON-PSEUDO/dashboard-hub.git
git push -u origin main
```

### 3. Activer GitHub Pages

1. Va dans **Settings → Pages**
2. Source : **Deploy from a branch**
3. Branche : `main` / `/ (root)`
4. Clique **Save**

Ton portail sera accessible à : `https://TON-PSEUDO.github.io/dashboard-hub/`

## Comment ajouter un dashboard

### Option A : Via l'interface

Clique sur **"+ Nouveau"** dans le portail, remplis le formulaire, et note le chemin URL que tu as indiqué. Ensuite, place le fichier HTML correspondant dans le dossier `dashboards/`.

> ⚠️ L'ajout dynamique via le bouton utilise `localStorage` pour la persistance locale. Pour que les changements soient visibles par tous (GitHub Pages), il faut aussi modifier le tableau `DASHBOARDS_DATA` dans `index.html`.

### Option B : En éditant le fichier (recommandé pour GitHub Pages)

Ouvre `index.html` et trouve le bloc `DASHBOARDS_DATA` en haut du `<script>`. Ajoute un objet :

```javascript
{
  id: "mon-nouveau-dash",
  title: "Mon super dashboard",
  description: "Description courte de ce que montre ce dashboard.",
  category: "AAP ESS",           // Doit correspondre à une catégorie existante
  date: "2026-03-15",
  status: "actif",                // actif | archivé | brouillon
  url: "./dashboards/mon-nouveau-dash.html",
  tags: ["tag1", "tag2"]
}
```

### Ajouter une nouvelle catégorie

Dans le même fichier, trouve `CATEGORIES_DATA` et ajoute :

```javascript
{ id: "Ma Catégorie", label: "Ma Catégorie", color: "#FF5722" }
```

## Alternatives à GitHub Pages

Le fichier `index.html` est 100% autonome (zéro dépendance serveur). Tu peux aussi :

- **En local** : Double-clique sur `index.html` → ça marche directement
- **Netlify** : Drag & drop du dossier sur [app.netlify.com/drop](https://app.netlify.com/drop)
- **Réseau interne** : Dépose le dossier sur un serveur intranet de la Région

## Personnalisation

- **Couleurs** : Modifie les variables CSS dans `:root { ... }` en haut du fichier
- **Titre/sous-titre** : Cherche "Dashboard Hub" et "DCC" dans le HTML
- **Logo** : Remplace le `⬡` par une image ou un autre emoji
