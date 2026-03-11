# Portfolio — Yacoub Ahmed Farah

Portfolio personnel (Développeur Full Stack Junior).  
Hébergé sur **GitHub Pages** pour que tout le monde puisse le voir en ligne.

---

## Voir le site en ligne

Une fois le dépôt publié et GitHub Pages activé, le site sera accessible à l’adresse :

- **Si le dépôt s’appelle `portfolio`** :  
  `https://VOTRE_PSEUDO_GITHUB.github.io/portfolio/`

- **Si le dépôt s’appelle exactement `VOTRE_PSEUDO_GITHUB.github.io`** :  
  `https://VOTRE_PSEUDO_GITHUB.github.io/`

---

## Comment publier ce portfolio sur GitHub (GitHub Pages)

### 1. Créer un compte GitHub (si besoin)

- Allez sur [github.com](https://github.com) et créez un compte.

### 2. Créer un nouveau dépôt (repository)

1. Cliquez sur **« + »** en haut à droite → **« New repository »**.
2. **Repository name** : par exemple `portfolio` ou `mon-portfolio`.
3. Choisissez **Public**.
4. Ne cochez pas « Add a README » (vous en avez déjà un).
5. Cliquez sur **« Create repository »**.

### 3. Envoyer vos fichiers sur GitHub

**Option A — Avec l’interface web (sans Git en ligne de commande)**  
1. Sur la page du dépôt, cliquez sur **« uploading an existing file »**.
2. Glissez-déposez les fichiers : **`index.html`** et **`README.md`** (et éventuellement **`portfolio (1).html`** si vous voulez le garder).
3. En bas de page : **« Commit changes »**.

**Option B — Avec Git en ligne de commande**  
Dans un terminal, à la racine du dossier `Jacob` (là où se trouvent `index.html` et `README.md`) :

```bash
git init
git add index.html README.md
git commit -m "Première version du portfolio"
git branch -M main
git remote add origin https://github.com/VOTRE_PSEUDO_GITHUB/portfolio.git
git push -u origin main
```

Remplacez `VOTRE_PSEUDO_GITHUB` et `portfolio` par votre pseudo et le nom de votre dépôt.

### 4. Activer GitHub Pages

1. Dans votre dépôt, allez dans **Settings** (Paramètres).
2. Dans le menu de gauche, cliquez sur **« Pages »** (sous « Code and automation »).
3. Sous **« Build and deployment »** → **Source** : choisissez **« Deploy from a branch »**.
4. **Branch** : `main` (ou `master`), dossier **`/ (root)`**.
5. Cliquez sur **Save**.
6. Attendez 1 à 2 minutes. Votre site sera en ligne à l’adresse indiquée en haut de la section Pages (ex. `https://VOTRE_PSEUDO_GITHUB.github.io/portfolio/`).

---

## Fichiers du projet

| Fichier            | Rôle |
|--------------------|------|
| **index.html**     | Page d’accueil du site (utilisée par GitHub Pages). |
| **portfolio (1).html** | Copie de travail du portfolio (optionnel). |
| **README.md**      | Ce fichier (présentation + instructions). |

---

## Mettre à jour le site

Après avoir modifié `index.html` (ou ajouté des fichiers) :

- **Interface web** : uploadez les fichiers modifiés dans le dépôt et faites **Commit**.
- **Ligne de commande** :
  ```bash
  git add .
  git commit -m "Mise à jour du portfolio"
  git push
  ```

La nouvelle version sera en ligne après quelques secondes ou minutes.

---

© 2025 — Yacoub Ahmed Farah
