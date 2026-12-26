# PulseBridge — Site public

Site produit et guide d'utilisation de PulseBridge destinés aux créateurs de contenu. Aucun code iOS/OBS, aucune capture personnelle et aucun secret n'est inclus dans ce dépôt public.

## Publication GitHub Pages
1. Créer un dépôt **public** distinct du dépôt source privé.
2. Pousser ces fichiers dans la branche `main`.
3. Dans Settings → Pages, choisir **Deploy from a branch**, `main`, `/ (root)`, puis Save.
4. Attendre la publication et vérifier le lien affiché par GitHub Pages.

Ce site présente PulseBridge et accompagne les utilisateurs, sans paiement ni liens d'achat. Pour un futur site de vente commerciale, choisir un hébergement adapté et vérifier les politiques GitHub Pages, les licences et mentions légales.

## Développement local
```bash
python3 -m http.server 8000
```
Ouvrir http://localhost:8000. Aucun build, framework, font distante ni analytics requis. Toutes les URLs locales sont relatives pour fonctionner dans un site projet.

## État
Bêta privée iOS sur TestFlight et installateur macOS signé/notarisé testés en interne sur iPhone 17 Pro, Mac Apple Silicon, OBS 32.1.2. Ne pas annoncer de téléchargement public ni de compatibilité non validée. Smart Pairing reste en développement. Les pages publiques présentent les bénéfices, la prise en main et l'assistance; garder compilation, CI, spécifications et détails de développement dans le dépôt privé. Le visuel de démonstration utilise une photo générée et une représentation de l'interface actuelle, sans codes de session réels.


## Langues du site / Website languages
- English (default): `index.html`, `guide.html` at the site root.
- Français : `fr/index.html`, `fr/guide.html`.
- Both versions share `assets/`. Keep page-specific language links, anchors, metadata and user-facing instructions in sync when updating either language. No browser-language redirect; the URL determines the selected language. Some app labels are currently in French, which is not changed by the website translation.
