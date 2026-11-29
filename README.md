# sama-Ecom

Application e-commerce moderne construite avec React, TypeScript et Vite. Elle présente une boutique responsive alimentée par une API simulée (dummyjson.com) et inclut un espace d’administration pour gérer les produits.

**Démo :** [sama-ecom.vercel.app](https://sama-ecom.vercel.app)

## Fonctionnalités

- Catalogue de produits
- Filtrage des produits par catégories
- Pages de détail des produits
- Navigation entre les sections de la boutique
- Présentation des informations, FAQ, blog et contact
- Interface d’administration
- Connexion administrateur
- Consultation, ajout et modification de produits
- Notifications utilisateur avec Sonner
- Page d’erreur 404
- Interface responsive

## Pages disponibles

| Route | Description |
|---|---|
| `/` | Page d’accueil |
| `/boutique` | Catalogue complet |
| `/boutique/:slug` | Produits d’une catégorie |
| `/boutique/:slug/:produit` | Détail d’un produit |
| `/a-propos` | À propos |
| `/faq` | Questions fréquentes |
| `/blog` | Blog |
| `/contact` | Contact |
| `/login` | Connexion administrateur |
| `/admin/mes-produits` | Gestion des produits |
| `/admin/add-product` | Ajout d’un produit |
| `/admin/update-product` | Modification d’un produit |

## Technologies

- React 19
- TypeScript
- Vite
- React Router
- Tailwind CSS
- Axios
- shadcn/ui et Base UI
- Lucide React et React Icons
- Sonner
- ESLint

## Structure du projet

```text
src/
├── assets/          # Images et ressources statiques
├── components/      # Composants réutilisables
│   ├── fetchApi/    # Requêtes et récupération des données
│   ├── formulaire/  # Composants de formulaires
│   └── ui/          # Composants d’interface
├── constante/       # Constantes de l’application
├── lib/             # Fonctions utilitaires
├── pages/           # Pages publiques et administration
├── types/           # Types TypeScript
├── App.tsx          # Configuration des routes
├── index.css        # Styles globaux
└── main.tsx         # Point d’entrée React
```

## Prérequis

- Node.js 20 ou supérieur
- npm

## Installation

Cloner le dépôt :

```bash
git clone https://github.com/issaniang17/sama-Ecom.git
cd sama-Ecom
```

Installer les dépendances :

```bash
npm install
```

Lancer le serveur de développement :

```bash
npm run dev
```

Le site est ensuite accessible à l’adresse indiquée par Vite, généralement `http://localhost:5173`.

## Scripts disponibles

| Commande | Description |
|---|---|
| `npm run dev` | Lance le serveur de développement |
| `npm run build` | Vérifie les types et génère le build de production |
| `npm run preview` | Prévisualise localement le build de production |
| `npm run lint` | Analyse le code avec ESLint |

## Build de production

```bash
npm run build
npm run preview
```

Les fichiers générés sont placés dans le dossier `dist/`.

## API

L’application utilise une fake API pour présenter les produits. Les données sont récupérées depuis les composants situés dans `src/components/fetchApi/`.

> Les informations administratives sont destinées à une démonstration frontend. Une connexion persistante ou une API métier complète n’est pas assurée sans backend supplémentaire.

## Auteur

Développé par [issaniang17](https://github.com/issaniang17).

## Licence

Ce projet ne contient pas de licence pour le moment.
