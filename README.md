# Royal Buffet — fichiers du site royalbuffet.fr

Ce dépôt contient **les fichiers du site en ligne royalbuffet.fr** : le code compilé (`.js`, `.css`), les images (`.webp`, `.jpg`, `.png`) et les vidéos (`.mp4`).

Le site est hébergé sur **Squarespace**, qui charge ces fichiers via le CDN **jsDelivr** :

```
https://cdn.jsdelivr.net/gh/websiteodyssey/royal-buffet@main/<nom-du-fichier>
```

## ⚠️ Règles importantes

- **Ne pas déplacer, renommer ou supprimer de fichier.** Le site va chercher chaque fichier à la racine, par son nom exact. Un fichier déplacé = une image ou une page cassée sur royalbuffet.fr.
- **Toute modification ici modifie le site en ligne** (en quelques minutes à quelques heures, le temps du cache jsDelivr). Ne rien envoyer « pour tester ».
- **Le dépôt doit rester public** : jsDelivr ne sert que les dépôts publics. Il ne contient que des fichiers déjà visibles par tout visiteur du site, sans aucun secret.

## D'où viennent ces fichiers

- **Code source** : dépôt privé `Odyssey-Technology-Fr/ody-client-websites`, dossier `sites/royal-buffet` (projet Vite + React).
- **Construction** : `vite build` avec la base `https://cdn.jsdelivr.net/gh/websiteodyssey/royal-buffet@main/`, puis les chemins `/images/…`, `/videos/…` et `assets/…` sont ramenés à la racine du dépôt (structure à plat).
- **Noms particuliers** : `bm-facade-*.webp` (façade Bordeaux-Mérignac) et `os-facade-*.webp` (façade Orléans-Saran) ont été renommés pour éviter un conflit avec `facade-*.webp` (Toulouse Route d'Espagne).

## Côté Squarespace

- **Outils pour site web → Injection de code** : blocs `ROYAL BUFFET REFONTE` (en-tête et pied de page) qui chargent le site depuis ce dépôt. Ne pas modifier ces blocs.
- **Mise en ligne / retour à l'ancien site** : première ligne de l'en-tête, `window.RB_REFONTE_EN_LIGNE = true;` (`false` = ancien site).
- **SEO de chaque page** : réglages SEO de la page + bloc `ROYAL BUFFET SEO` dans l'injection de code de la page.
- **Redirections des anciennes adresses** : Paramètres → Outils de développement → Mappages des URL.

## Mettre à jour le site

1. Modifier le code source dans `ody-client-websites/sites/royal-buffet`.
2. Recompiler avec la base jsDelivr ci-dessus et ramener les fichiers à plat.
3. Envoyer les fichiers modifiés ici (même nom = remplacement). Si le nom du fichier principal `index-*.js` / `index-*.css` change, mettre aussi à jour les blocs `ROYAL BUFFET REFONTE` dans Squarespace.
4. Optionnel : vider le cache jsDelivr via `https://purge.jsdelivr.net/gh/websiteodyssey/royal-buffet@main/<fichier>`.
