# Pack A7 HQ - GitHub Pages

Fichiers :
- index.html : version HQ avec export PDF haute résolution (scale 4x, PNG, fonts ready)
- manifest.json : PWA manifest
- sw.js : service worker minimal

Déploiement :
1. Pousser le contenu du dossier à la racine de votre repo GitHub Pages
2. Activer Pages sur la branche main / root
3. Ouvrir https://<user>.github.io/<repo>/

Option : supprimer manifest.json + sw.js et commenter le bloc serviceWorker dans index.html pour une version 100% statique.
