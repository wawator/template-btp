# Template vitrine — Artisan BTP

Template HTML/CSS/JS statique, mobile-first, sans dépendances npm.  
Conçu pour les artisans du BTP en Touraine par **Edward Webdesign**.

---

## Structure du projet

```
template-btp/
├── index.html              Page unique (SPA)
├── css/
│   └── style.css           Styles + variables de personnalisation
├── js/
│   └── main.js             Menu mobile, formulaire AJAX, nav active
├── assets/
│   ├── hero.jpg            (à fournir) Photo de fond hero
│   ├── logo.svg            (à fournir) Logo client
│   ├── og-image.jpg        (à fournir) Image Open Graph 1200×630
│   ├── favicon.svg         (à fournir) Favicon
│   └── realisation-*.jpg   (à fournir) Photos chantiers
├── README.md               Ce fichier
├── PERSONNALISATION.md     Checklist de mise à jour par client
└── .gitignore
```

---

## Sections de la page

| Ancre | Contenu |
|---|---|
| `#hero` | Titre, accroche, CTA devis |
| `#bandeau-confiance` | Certifications, délais, garanties |
| `#services` | Grille 6 cartes prestations |
| `#realisations` | Galerie 6 photos chantiers |
| `#pourquoi` | 4 chiffres clés sur fond sombre |
| `#temoignages` | 3 avis clients |
| `#contact` | Infos + formulaire Formspree |

---

## Personnalisation rapide

Toutes les variables de marque sont centralisées dans `css/style.css` :

```css
:root {
  --couleur-primaire:   #C0392B;  /* rouge brique */
  --couleur-secondaire: #2C3E50;  /* anthracite */
  --couleur-accent:     #E67E22;  /* ocre */
  /* ... */
}
```

Voir **PERSONNALISATION.md** pour la checklist complète.

---

## Formulaire de contact

Le formulaire utilise **Formspree** (gratuit jusqu'à 50 soumissions/mois).

1. Créer un compte sur [formspree.io](https://formspree.io)
2. Créer un nouveau formulaire → copier l'identifiant
3. Dans `index.html`, remplacer `FORMSPREE_ID` :
   ```html
   action="https://formspree.io/f/FORMSPREE_ID"
   ```

L'envoi est géré en AJAX dans `js/main.js` — aucun rechargement de page.

---

## Déploiement

Le site est **100% statique** : aucun serveur, aucun build.

Options de déploiement recommandées :

| Hébergeur | Gratuit | Custom domain | HTTPS |
|---|---|---|---|
| GitHub Pages | ✅ | ✅ | ✅ |
| Netlify | ✅ | ✅ | ✅ |
| Infomaniak Sites | ✅ (basique) | ✅ | ✅ |
| OVH Web | payant | ✅ | ✅ |

---

## Navigateurs supportés

- Chrome / Edge / Firefox / Safari — 2 dernières versions
- iOS Safari 15+, Android Chrome 110+
- IE non supporté (fin de vie Microsoft)

---

## Licence

Usage commercial réservé aux clients d'**Edward Webdesign**.  
Ne pas redistribuer sans autorisation.
