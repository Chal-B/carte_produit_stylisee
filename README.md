<div align="center">

# 🛍️ SHOPLINE

**Catalogue e-commerce minimaliste avec 3 cartes produit stylisées, badges dynamiques et notation en étoiles CSS**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS)
[![Akieni Academy](https://img.shields.io/badge/Akieni-Academy-2563eb?style=flat-square)](https://akieni.com)
[![W3C](https://img.shields.io/badge/W3C-Validé-22c55e?style=flat-square)](https://validator.w3.org/)

[![Licence](https://img.shields.io/badge/licence-MIT-blue.svg)](#-licence)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](#)
[![Build](https://img.shields.io/badge/build-passing-brightgreen.svg)](#)
[![Stars](https://img.shields.io/github/stars/Chal-B/carte_produit_stylisee?style=social)](https://github.com/Chal-B/carte_produit_stylisee)

[Aperçu ](#-Aperçu ) · [Installation](#-installation) · [Architecture](#-architecture-du-projet) · [Contribuer](#-contribuer) · [Contact](#-contact)

</div>

---

## 📖 Table des matières

- [À propos](#-à-propos)
- [Fonctionnalités](#-fonctionnalités)
- [Aperçu ](#-Aperçu )
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Architecture du projet](#-architecture-du-projet)
- [Technologies utilisées](#-technologies-utilisées)
- [Tests](#-tests)
- [Contribuer](#-contribuer)
- [Licence](#-licence)
- [Contact](#-contact)

---

##  À propos

SHOPLINE est une vitrine e-commerce statique inspirée du thème **Phlox Shop**. Elle met en avant une sélection mode et streetwear via **3 cartes produit** au format 300×400 px, avec prix barrés, badges promo et boutons d'action.

> 💡 Pas de JavaScript, pas de framework — uniquement HTML sémantique et CSS avancé.

##  Fonctionnalités

- ✅ **3 cartes produit** — dimensions fixes 300×400 px avec ombres et hover
- ✅ **Badges dynamiques** — PROMO, EN STOCK via `:nth-child`
- ✅ **Étoiles CSS** — notation visuelle sans image
- ✅ **Descriptions tronquées** — `line-clamp` sur 2 lignes
- ✅ **Variables CSS** — palette cohérente (`#f42c37`)

##  Aperçu 

![Aperçu du catalogue SHOPLINE](preview.png)

🔗 **Fichier à ouvrir** : `products.html`

##  Prérequis

- Navigateur web moderne (Chrome, Firefox, Edge, Safari)
- *(Optionnel)* [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

##  Installation

```bash
git clone https://github.com/Chal-B/carte_produit_stylisee.git
cd carte_produit_stylisee
```

Ouvrir **`products.html`** dans le navigateur (double-clic ou Live Server).

##  Utilisation

Aucune commande à lancer. Le projet est entièrement statique :

1. Cloner ou télécharger le dépôt
2. Ouvrir `products.html`
3. Parcourir le catalogue SHOPLINE

##  Architecture du projet

```
carte_produit_stylisee/
├── products.html       # Point d'entrée
├── styles.css          # Styles Phlox / SHOPLINE
├── images/
│   ├── shopline.svg
│   ├── image5-removebg-preview.png
│   ├── image7-removebg-preview.png
│   └── image8-removebg-preview.png
├── preview.png
└── README.md
```

## Technologies utilisées

| Catégorie | Technologie |
|---|---|
| Structure | HTML5 sémantique (`ul > li > article`) |
| Styles | CSS3 — variables, flexbox, `:nth-child`, `line-clamp` |
| Typographie | Poppins (Google Fonts) |
| Validation | W3C HTML + CSS |

##  Tests

Validation manuelle recommandée :

- [Validateur HTML W3C](https://validator.w3.org/#validate_by_input)
- [Validateur CSS W3C](https://jigsaw.w3.org/css-validator/)

## 📬 Contact

**MALONGA Saint Chalbhery** — [GitHub @Chal-B](https://github.com/Chal-B) — saintmlg@icloud.com

Lien du projet : [https://github.com/Chal-B/carte_produit_stylisee](https://github.com/Chal-B/carte_produit_stylisee)

---
