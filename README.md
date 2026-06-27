# TrocUp — Plateforme de troc en microservices

TrocUp est une plateforme d'échange d'objets sans argent. Les utilisateurs publient des articles, initient des transactions et négocient via une messagerie en temps réel. La valeur des objets est estimée par IA pour garantir des échanges équitables.

Projet réalisé en équipe de 8 dans le cadre du Bachelor ETNA (2024).

## Stack

**Backend**
- Go + Fiber — 4 microservices REST indépendants
- MongoDB Atlas — base de données documentaire
- Docker — conteneurisation de chaque service
- GitHub Actions — CI/CD par service
- Clerk — authentification et gestion des sessions JWT

**Frontend**
- Next.js 14 + TypeScript
- Tailwind CSS + Shadcn/ui
- React Query + Zustand + Zod

**Services externes**
- Cloudinary — stockage des images
- Azure Cognitive Services — identification des objets (IA)
- Dataiku — estimation de la valeur des articles

## Architecture

```
trocup-nextjs-go-microservices/
├── trocup-front/        # Next.js — interface utilisateur
├── trocup-user/         # Gestion des profils et authentification
├── trocup-article/      # Catalogue d'annonces
├── trocup-transaction/  # Cycle de vie des échanges
└── trocup-message/      # Messagerie temps réel (WebSocket)
```

Chaque service backend suit une architecture en couches : **routes → handlers → services → repository**.

## Microservices

### trocup-message
Messagerie entre utilisateurs, développée de bout en bout.

- WebSocket (`/ws`) pour la communication temps réel
- CRUD complet : création, lecture par room, suppression de messages
- Middleware d'authentification Clerk (vérification token Bearer)
- Routes publiques (`/api`) et protégées (`/api/protected`)
- Tests unitaires couvrant l'ensemble des handlers et du WebSocket

### trocup-article
- CRUD des annonces (états : NEW / LIKE_NEW / GOOD_CONDITION / TO_REPAIR)
- Gestion des types de livraison (PICKUP / SHIPPING / BOTH)
- Filtrage par catégorie, état, géolocalisation

### trocup-transaction
- Cycle de vie : PENDING → ACCEPTED / REFUSED / CANCELLED / COMPLETED
- Route de récupération des transactions par utilisateur

### trocup-user
- Profils utilisateurs avec adresses géolocalisées
- Système de crédit et balance
- Middleware admin (vérification du rôle Clerk)

### trocup-front
- Onboarding, catalogue d'articles, messagerie, profil, panneau admin
- Approche mobile-first, design system sur mesure

## Lancement

Chaque service est indépendant. Référez-vous au `README.md` de chaque dossier pour les instructions de démarrage.

```bash
# Backend (exemple trocup-message)
cd trocup-message
cp .env.example .env
go mod tidy
go run main.go

# Frontend
cd trocup-front
pnpm install
pnpm dev
```

## Contexte

Projet Long Intégré (PLI) — Bachelor ETNA, année 2023-2024. Objectif : concevoir un POC de A à Z, de l'idée au déploiement, en autonomie d'équipe. Architecture microservices choisie pour la modularité, la scalabilité et la résilience indépendante des services.
