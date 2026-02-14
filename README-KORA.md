# Kora - Application VTC PWA pour l'Afrique

Application de transport VTC premium développée avec Next.js 14, TypeScript et Google Maps API, spécialement conçue pour le marché africain.

## 🚀 Fonctionnalités Premium

- **Design Premium**: Dégradés jaune/noir/gris avec glassmorphism
- **PWA Complète**: Installation native, notifications, hors-ligne
- **Multi-rôles**: Client, Chauffeur, Admin
- **Google Maps**: Carte interactive avec autocomplete et directions
- **Interface Mobile-First**: Bottom sheet animé et responsive
- **Base PostgreSQL**: Schéma complet avec UUID et relations

## 🛠️ Stack Technique

- **Framework**: Next.js 14 (App Router)
- **Langage**: TypeScript strict
- **Styling**: Tailwind CSS (design premium)
- **Maps**: Google Maps API (@react-google-maps/api)
- **Database**: PostgreSQL avec schéma complet
- **PWA**: Manifest complet avec icônes
- **Icons**: Lucide React

## 📦 Installation

### 1. Installer les dépendances

```bash
npm install @react-google-maps/api lucide-react
# ou
yarn add @react-google-maps/api lucide-react
```

### 2. Configurer l'environnement

Créez un fichier `.env.local` à la racine :

```env
# Base de données PostgreSQL
DATABASE_URL="postgres://user:password@localhost:5432/kora"

# Google Maps API
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY="VOTRE_CLÉ_API_GOOGLE_MAPS_ICI"

# Configuration (optionnel)
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### 3. Configurer Google Maps API

1. Allez sur [Google Cloud Console](https://console.cloud.google.com/)
2. Créez un nouveau projet ou sélectionnez-en un existant
3. Activez les APIs suivantes :
   - **Maps JavaScript API**
   - **Places API**
   - **Geocoding API**
   - **Directions API**
4. Générez une clé API avec restrictions si nécessaire
5. Ajoutez la clé dans votre `.env.local`

### 4. Démarrer l'application

```bash
npm run dev
# ou
yarn dev
```

Ouvrez [http://localhost:3000](http://localhost:3000) dans votre navigateur.

## 📱 Utilisation

### Flow Client (KoraGO)

1. **Page d'accueil**: Choisissez "Je suis un Client"
2. **Login**: Utilisez les identifiants de démo ou créez un compte
3. **Dashboard**: Interface avec carte et panneau coulissant
4. **Réservation**: 
   - Entrez votre destination
   - Choisissez Taxi/Moto
   - Option covoiturage (-30%)
   - Confirmez la course
5. **Suivi**: Suivez votre chauffeur en temps réel
6. **Fin**: Notez votre course et terminez

### Identifiants de démo

- **Client**: `+2250789456123` / `client123`
- **Chauffeur**: `+2250789456124` / `chauffeur123`  
- **Admin**: `+2250789456125` / `admin123`

## 🏗️ Structure du Projet

```
├── app/
│   ├── page.tsx                    # Page d'accueil avec sélection de rôle
│   ├── auth/
│   │   └── login/
│   │       └── page.tsx            # Login multi-rôles
│   └── client/
│       └── dashboard/
│           └── page.tsx            # Interface client KoraGO
├── components/                     # Composants réutilisables
├── types/
│   └── index.ts                   # Types TypeScript complets
├── manifest.ts                     # Configuration PWA
└── README-KORA.md                  # Ce fichier
```

## 🎨 Design System

### Couleurs
- **Primaire**: Jaune (`#FCD34D`)
- **Secondaire**: Noir (`#000000`)
- **Accent**: Gris (`#6B7280`)
- **Success**: Vert (`#10B981`)
- **Error**: Rouge (`#EF4444`)

### Composants UI
- **Glassmorphism**: `bg-black/90 backdrop-blur-xl`
- **Dégradés**: `bg-gradient-to-br from-yellow-400 to-yellow-600`
- **Arrondis**: `rounded-3xl` (gros), `rounded-2xl` (moyen)
- **Ombres**: `shadow-2xl` pour effet premium

### Animations
- **Transitions**: `transition-all duration-300`
- **Hover**: `hover:scale-105` pour les cartes
- **Loading**: `animate-spin` pour les spinners
- **Pulse**: `animate-pulse` pour les effets décoratifs

## 🗄️ Base de Données

Le schéma PostgreSQL complet est inclus avec :

- **Users**: Rôles (client/chauffeur/admin), vérification
- **Vehicles**: Types (taxi/moto), documents associés
- **Courses**: Statuts, prix, notes, positions
- **Documents**: Upload et validation des fichiers
- **Reservations**: Covoiturage, programmation
- **Avis**: Système de notation bidirectionnel
- **Positions**: Tracking GPS en temps réel

### Fonctions SQL avancées

- `chauffeurs_proches()`: Recherche géolocalisée
- `chauffeur_stats`: Vue agrégée des statistiques
- Index optimisés pour la performance

## 🚀 Déploiement PWA

### Build pour production

```bash
npm run build
npm run start
```

### Configuration PWA

L'application est configurée pour être une PWA complète :

- **Manifest**: Icônes multiples, shortcuts, screenshots
- **Service Worker**: Génération automatique par Next.js
- **Installation**: Prompt d'installation automatique
- **Offline**: Cache des ressources statiques

### Déploiement recommandé

1. **Vercel** (recommandé pour Next.js)
2. **Netlify** avec build statique
3. **AWS Amplify** pour les applications full-stack
4. **Hébergement propre** avec Docker

## 🔧 Personnalisation

### Modifier les couleurs

Dans les fichiers Tailwind :

```typescript
// Couleurs personnalisées dans tailwind.config.js
theme: {
  extend: {
    colors: {
      'kora-yellow': '#FCD34D',
      'kora-dark': '#000000',
      'kora-gray': '#6B7280',
    }
  }
}
```

### Adapter les coordonnées

Modifiez la position par défaut dans `app/client/dashboard/page.tsx` :

```typescript
const center = {
  lat: 6.1319,  // Ex: Abidjan
  lng: -1.2129,
};
```

### Personnaliser les prix

Adaptez le calcul des prix dans la fonction `calculateDistance` :

```typescript
const basePrice = selectedVehicleType === 'taxi' ? 1500 : 800;
const price = Math.round(basePrice + (distance * 500) * (covoiturage ? 0.7 : 1));
```

## 🐛 Débogage

### Problèmes courants

1. **Google Maps ne charge pas**
   - Vérifiez votre clé API dans `.env.local`
   - Assurez-vous que les APIs sont activées dans Google Cloud

2. **Géolocalisation bloquée**
   - L'application utilise une position par défaut (Abidjan)
   - Acceptez la géolocalisation dans votre navigateur

3. **Build échoue**
   - Vérifiez toutes les importations TypeScript
   - Assurez-vous que les types sont corrects

### Logs et monitoring

```typescript
// Activer les logs de debug
console.log('Kora Debug:', { userPosition, destination, etatCourse });
```

## 🤝 Contribuer

### Normes de code

- **TypeScript**: Strict mode activé
- **Tailwind**: Classes utilitaires uniquement
- **Components**: Fonctionnels avec hooks
- **Naming**: Français pour l'UI, Anglais pour le code

### Git workflow

```bash
git checkout -b feature/nouvelle-fonctionnalite
git commit -m "feat: ajouter nouvelle fonctionnalité"
git push origin feature/nouvelle-fonctionnalite
```

## 📄 Licence

Ce projet est développé pour le hackathon Kora. Tous droits réservés.

## 🆘 Support

Pour toute question ou problème :

1. Vérifiez ce README
2. Consultez les logs de la console
3. Testez avec les identifiants de démo
4. Vérifiez votre configuration `.env.local`

---

**Développé avec ❤️ pour Kora - La mobilité intelligente**
