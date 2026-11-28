# Application e-commerce

Application de vente en ligne responsive développée avec React et TypeScript. Elle présente des appareils électroniques haut de gamme : écouteurs, montres connectées, écrans et téléphones, avec filtrage par catégorie, recherche de produits, fiches détaillées et interface de commande.

## Fonctionnalités

- Page d’accueil responsive avec produits recommandés et articles
- Catalogue avec les catégories suivantes :
  - Tous les produits
  - Écouteurs
  - Écrans
  - Montres
  - Téléphones
- Recherche de produits avec suggestions instantanées
- Pages détaillées des produits
- Produits associés, témoignages, garantie et informations de livraison
- Interface de commande avec gestion des quantités
- Sélection du pays dans le formulaire de commande
- Pages À propos, Blog, FAQ et Contact
- Navigation responsive adaptée aux ordinateurs et appareils mobiles

## Technologies utilisées

- React 19
- TypeScript 6
- Vite 8
- React Router 7
- Tailwind CSS 4 avec son plugin Vite
- Lucide React et React Icons
- ESLint

## Structure du projet

```text
src/
├── assets/       Images des produits et de l’interface, classées par catégorie
├── components/   Composants réutilisables, cartes, navigation, pied de page
├── constante/    Catalogue des produits et contenus partagés
├── pages/        Accueil, boutique, fiche produit et pages informatives
├── types/        Interfaces TypeScript des données de l’application
├── App.tsx       Routes et mise en page principale
├── main.tsx      Point d’entrée de l’application React
└── index.css     Styles globaux

public/           Ressources SVG publiques
```

## Routes de l’application

| Route | Page |
| --- | --- |
| `/` | Accueil |
| `/shop` | Catalogue complet |
| `/shop/headphones` | Écouteurs |
| `/shop/displays` | Écrans |
| `/shop/watches` | Montres |
| `/shop/phones` | Téléphones |
| `/shop/:productDetails` | Détails du produit |
| `/about` | À propos |
| `/blog` | Blog |
| `/faq` | FAQ |
| `/contact` | Contact |

## Démarrage

### Prérequis

- Node.js
- npm

### Installation

```bash
git clone https://github.com/issaniang17/e-commerceApp.git
cd e-commerceApp
npm install
```

### Lancer le serveur de développement

```bash
npm run dev
```

Ouvrez ensuite l’adresse locale affichée par Vite dans votre navigateur.

### Construire l’application

```bash
npm run build
```

### Prévisualiser la version de production

```bash
npm run preview
```

### Exécuter le lint

```bash
npm run lint
```

## Service externe

La liste des pays du formulaire de commande est récupérée depuis :

```text
https://countries.dev/countries?fields=name
```

Une connexion Internet est nécessaire pour cette requête.

## Remarques

- Les informations des produits sont stockées localement dans `src/constante/constante.tsx`.
- Le formulaire de commande est actuellement géré côté client et n’envoie aucune commande à un backend.
- La route `/blog` est enregistrée, mais sa page utilise actuellement un composant vide.
