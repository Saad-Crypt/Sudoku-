# Sudoku PWA → APK

## Fichiers du projet
```
sudoku-pwa/
├── index.html      ← Application principale
├── manifest.json   ← Configuration PWA (obligatoire)
├── sw.js           ← Service Worker (mode hors-ligne)
├── icon-192.png    ← Icône 192×192 px  ← À AJOUTER
└── icon-512.png    ← Icône 512×512 px  ← À AJOUTER
```

---

## Étape 1 — Créer les icônes
Créez 2 images PNG carrées (fond bleu #2196f3 avec "S" blanc) :
- `icon-192.png` → 192×192 px
- `icon-512.png` → 512×512 px

Outil gratuit : https://favicon.io/favicon-generator/

---

## Étape 2 — Mettre sur GitHub
1. Aller sur https://github.com → "New repository"
2. Nom : `sudoku-pwa` → Public → Create
3. Uploader tous les fichiers (index.html, manifest.json, sw.js, icon-192.png, icon-512.png)

---

## Étape 3 — Déployer sur Netlify
1. Aller sur https://netlify.com → "Add new site" → "Import from Git"
2. Connecter GitHub → choisir `sudoku-pwa`
3. Laisser les paramètres par défaut → "Deploy site"
4. URL obtenue : `https://votre-app.netlify.app`

---

## Étape 4 — Générer l'APK
1. Aller sur https://pwabuilder.com
2. Entrer votre URL Netlify → "Start"
3. Attendre l'analyse (score PWA doit être vert ✅)
4. Cliquer "Android" → "Generate Package"
5. Télécharger le `.apk`

---

## Installer l'APK sur Android
1. Transférer le fichier `.apk` sur le téléphone
2. Aller dans Paramètres → Sécurité → Autoriser sources inconnues
3. Ouvrir le fichier `.apk` → Installer
