# PulseBridge — Site public

Vitrine et guide d'utilisation statiques du projet PulseBridge. Aucun code iOS/OBS, aucune capture personnelle et aucun secret n'est inclus dans ce dépôt public.

## Publication GitHub Pages
1. Créer un dépôt **public** distinct du dépôt source privé.
2. Pousser ces fichiers dans la branche `main`.
3. Dans Settings → Pages, choisir **Deploy from a branch**, `main`, `/ (root)`, puis Save.
4. Attendre la publication et vérifier le lien affiché par GitHub Pages.

Ce site est un espace de documentation / présentation du prototype, sans paiement ni liens d'achat. Pour un futur site de vente commerciale, choisir un hébergement adapté et vérifier les politiques GitHub Pages, les licences et mentions légales.

## Développement local
```bash
python3 -m http.server 8000
```
Ouvrir http://localhost:8000. Aucun build, framework, font distante ni analytics requis. Toutes les URLs locales sont relatives pour fonctionner dans un site projet.

## État
Un prototype source 0.3.0 ; ne pas présenter comme distribué ni validé sur appareil réel. Mettre à jour la documentation publique après chaque validation effective. L'illustration de la caméra est conceptuelle, pas une capture du produit final.
