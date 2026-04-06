# Checklist de personnalisation — Template vitrine artisan BTP

Suivre ces étapes dans l'ordre pour mettre le template en production pour un nouveau client.

---

## 1. Variables CSS (`css/style.css`)

Modifier les valeurs en haut du fichier, dans le bloc `:root` :

| Variable | Description | Exemple |
|---|---|---|
| `--nom-entreprise` | Raison sociale | `"Martin Plâtrerie"` |
| `--slogan` | Phrase d'accroche header | `"Plâtrier-plaquiste à Blois"` |
| `--ville` | Ville principale | `"Blois"` |
| `--departement` | Département | `"Loir-et-Cher (41)"` |
| `--couleur-primaire` | Couleur principale (boutons, accents) | `#1A6B3C` |
| `--couleur-primaire-fonce` | Variante sombre pour hover | `#145430` |
| `--couleur-secondaire` | Titres, header, footer | `#1C2B3A` |
| `--couleur-accent` | Chiffres clés, étoiles | `#F59E0B` |

---

## 2. HTML — Métadonnées SEO (`index.html`, lignes 9–17)

- [ ] `<title>` : nom + métier + ville
- [ ] `<meta name="description">` : description unique 140–160 caractères
- [ ] `<link rel="canonical">` : URL définitive du site
- [ ] `og:title`, `og:description`, `og:image` : données Open Graph
- [ ] `assets/og-image.jpg` : photo 1200×630 px pour partages réseaux sociaux

---

## 3. Header — Logo et nom

- [ ] **Logo texte** (par défaut) : modifier le texte dans `.logo-texte` (lignes 61–64)
- [ ] **Logo image** : décommenter la ligne `<img>` et commenter le logo texte (lignes 58–64)
  - Fournir `assets/logo.svg` (ou `.png`) — hauteur recommandée 44px, fond transparent

---

## 4. Section Hero (`#hero`)

- [ ] Badge : ville et métier (`p.hero-badge`)
- [ ] Titre H1 : accroche personnalisée
- [ ] Sous-titre : spécialités + nombre de chantiers + année création
- [ ] Photo de fond : placer `assets/hero.jpg` (paysage, 1920×1080 minimum)
  - La variable CSS `background-image` est dans `.hero-bg` (style.css)

---

## 5. Section Services (`#services`)

- [ ] Conserver uniquement les 4–6 prestations réelles du client
- [ ] Adapter titres, descriptions et emojis à l'activité
- [ ] Supprimer les cartes non pertinentes (ex. : retirer "Démolition" pour un peintre)

---

## 6. Section Réalisations (`#realisations`)

- [ ] Remplacer les placeholders `📷` par de vraies photos :
  - Format recommandé : 800×600 px, JPEG optimisé (< 150 Ko)
  - Remplacer `<span class="img-placeholder">` par `<img src="assets/realisation-X.jpg" alt="..." />`
- [ ] Adapter les tags (Extension, Rénovation…) et titres aux vrais chantiers
- [ ] Adapter les villes dans les titres

---

## 7. Section Chiffres clés (`#pourquoi`)

- [ ] Années d'expérience (`.pourquoi-chiffre`)
- [ ] Nombre de chantiers réalisés
- [ ] Délai de réponse au devis
- [ ] Modifier la description de la section si nécessaire

---

## 8. Section Témoignages (`#temoignages`)

- [ ] Remplacer par de vrais avis clients (avec accord)
- [ ] Adapter prénoms, noms et villes
- [ ] Mettre à jour le nombre d'avis Google dans le sous-titre

---

## 9. Section Contact (`#contact`)

- [ ] **Téléphone** : `href="tel:+33XXXXXXXXX"` + texte affiché
- [ ] **Email** : `href="mailto:contact@…"` + texte affiché
- [ ] **Adresse / ville**
- [ ] **Horaires**
- [ ] **Zones d'intervention** : modifier les `<span class="zone-tag">`
- [ ] **Formspree** : remplacer `FORMSPREE_ID` dans `action="https://formspree.io/f/FORMSPREE_ID"`
  - Créer un compte sur formspree.io → New Form → copier l'ID (ex. `xpzgabcd`)

---

## 10. Footer

- [ ] Nom de l'entreprise (`.footer-logo-texte`)
- [ ] Description courte
- [ ] Téléphone et email (liens `tel:` et `mailto:`)
- [ ] Ville
- [ ] **SIRET** : remplacer `000 000 000 00000`
- [ ] Année dans `<span id="annee">` — remplie automatiquement par JS

---

## 11. Assets finaux à préparer

| Fichier | Taille conseillée | Usage |
|---|---|---|
| `assets/logo.svg` | — | Logo SVG vectoriel |
| `assets/hero.jpg` | 1920×1080 px, < 300 Ko | Fond de la section hero |
| `assets/og-image.jpg` | 1200×630 px, < 200 Ko | Partages réseaux sociaux |
| `assets/favicon.svg` | 32×32 ou vectoriel | Onglet navigateur |
| `assets/realisation-1.jpg` … | 800×600 px, < 150 Ko | Photos chantiers |

---

## 12. Vérifications avant mise en ligne

- [ ] Tester sur mobile (Chrome DevTools → iPhone 375 px)
- [ ] Vérifier le formulaire avec un vrai envoi Formspree (email de test)
- [ ] Valider le HTML : [validator.w3.org](https://validator.w3.org)
- [ ] Vérifier le score Lighthouse (Perf / SEO / Accessibilité > 90)
- [ ] Ajouter le site dans Google Search Console après déploiement
