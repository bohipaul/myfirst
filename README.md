# Aviation Civile de Côte d'Ivoire

Portail web officiel présentant le secteur de l'aviation civile de Côte d'Ivoire.

## Aperçu

Cette application Next.js présente :
- **Aéroport Félix Houphouët-Boigny** - L'aéroport international d'Abidjan
- **Compagnies aériennes** - Airlines nationales et internationales opérant en Côte d'Ivoire
- **Réglementation et sécurité** - Informations sur l'ANAC (Agence Nationale de l'Aviation Civile)
- **Statistiques clés** - 40+ destinations internationales, 3M+ passagers annuels

## Stack Technique

| Catégorie | Technologie |
|-----------|-------------|
| **Framework** | Next.js 15.3.1 (App Router, Export Statique) |
| **UI** | React 19, Tailwind CSS 4 |
| **Notifications** | react-toastify 11 |
| **Polices** | Geist (Vercel) |
| **Déploiement** | Docker (Node.js 20 Alpine) |

## Structure du Projet

```
src/app/
├── page.jsx       # Page d'accueil principale
├── layout.js      # Layout racine (métadonnées, polices)
└── globals.css    # Styles Tailwind CSS
public/            # Assets statiques
out/               # Sortie de build (fichiers statiques)
```

## Démarrage Rapide

### Développement

```bash
npm install
npm run dev
```

Ouvrir [http://localhost:3000](http://localhost:3000) dans votre navigateur.

### Production

```bash
npm run build
npm start
```

### Docker

```bash
docker build -t aviation-ci .
docker run -p 3002:3002 aviation-ci
```

L'application sera disponible sur [http://localhost:3002](http://localhost:3002).

## Points d'Entrée

| Fichier | Description |
|---------|-------------|
| `src/app/page.jsx` | Composant principal de la page d'accueil |
| `src/app/layout.js` | Layout racine avec métadonnées et polices |
| `next.config.mjs` | Configuration Next.js (mode export statique) |
| `Dockerfile` | Configuration du conteneur de production |

## Scripts Disponibles

- `npm run dev` - Serveur de développement avec Turbopack
- `npm run build` - Build de production (export statique vers `/out`)
- `npm start` - Serveur de production
- `npm run lint` - Linting du code

## Configuration

L'application utilise l'export statique (`output: 'export'` dans `next.config.mjs`), générant des fichiers HTML/CSS/JS statiques dans le dossier `/out`.
