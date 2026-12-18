# Rapport SEO — TP2 : Déploiement sur Git et optimisation

## 1. Contexte
Dans le cadre du TP2 (R3.14 Déploiement de services), nous avons analysé la page `index.html` du dossier `TP_seo` afin d'identifier et de corriger les problèmes de référencement naturel (SEO).

## 2. Problèmes identifiés
1. **Métadonnées insuffisantes** : la balise `<meta name="description">` était vide et le `<title>` (`Bakery`) était trop générique et peu informatif.
2. **Directives d'indexation manquantes** : absence de balise `<meta name="robots">` et de lien canonique `<link rel="canonical">`.
3. **Images mal optimisées pour le SEO et l'accessibilité** : attribut `alt` vide pour `bread.jpg` et trop vague pour `bakery.jpg` (`Our bakery`). Absence de chargement différé (`loading="lazy"`).
4. **Sémantique HTML perfectible** : le contenu principal n'était pas encadré par une balise `<main>`, et le lien actif de navigation n'avait pas d'attribut `aria-current="page"`.
5. **Absence de fichiers de dialogue avec les robots** : aucun fichier `robots.txt` ni `sitemap.xml` n'était présent à la racine du site.
6. **Année de copyright figée** : la mention affichait `2024`.

## 3. Corrections apportées
- **`index.html`** :
  - Rédaction d'un `<title>` descriptif et ciblé (< 70 caractères) : `Artisan Sourdough Bakery & Fresh Pastries | Our Bakery`.
  - Ajout d'une `<meta name="description">` complète et pertinente.
  - Ajout des balises `<meta name="keywords">`, `<meta name="author">`, `<meta name="robots" content="index, follow">` et `<link rel="canonical">`.
  - Ajout de la balise sémantique `<main>`, d'un `aria-label` sur `<nav>` et de `aria-current="page"` sur le lien actif.
  - Enrichissement des attributs `alt` des images (`bread.jpg` et `bakery.jpg`) et ajout de `loading="lazy"`.
  - Mise à jour de l'année de copyright (`2026`).
- **`robots.txt`** : autorisation de l'indexation du site et indication de l'emplacement du `sitemap.xml`.
- **`sitemap.xml`** : référencement des pages principales (`index.html`, `about.html`, `products.html`, `contact.html`).

## 4. Remarque avant déploiement
Pensez à remplacer `https://example.com/` par l'URL réelle de votre site GitHub Pages dans :
- `<link rel="canonical">` dans `index.html`
- `Sitemap:` dans `robots.txt`
- les balises `<loc>` dans `sitemap.xml`

Note : le fichier `.htaccess` (redirections HTTP `301`, `410`, etc.) n'est pas utilisé sur GitHub Pages, qui ne tourne pas sous Apache.
