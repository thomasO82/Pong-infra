# 🏓 Pong-infra

Ce dépôt permet de centraliser le lancement de l'application **Pong**, composée de :

- 🎮 Frontend : React + Vite  
- 🧠 Backend : Express + Prisma  
- 🗄️ Base de données : PostgreSQL
- 🔁 Environnements : développement et production  

---

## 📦 Dépôts liés

Ce projet s'appuie sur deux autres dépôts GitHub :

- [Pong-frontend](https://github.com/thomasO82/Pong-front.git) — Application cliente (Vite)
- [Pong-backend](https://github.com/thomasO82/Pong-back.git) — API Node.js + Prisma

---

## 📁 Structure du projet

```
pong-infra/
├── backend/                   # Cloné automatiquement
├── frontend/                  # Cloné automatiquement
├── db/                        # À créer manuellement (fichier .env DB)
├── docker-compose.yaml        # Configuration production
├── docker-compose.dev.yml     # Configuration développement
├── init.sh                    # Script d'installation
└── README.md
```

---

## ⚙️ Installation & lancement

### 1. Cloner ce dépôt

```bash
git clone https://github.com/thomasO82/Pong-infra.git
cd Pong-infra
```

### 2. Lancer le script d'initialisation

Il clone automatiquement les dépôts du frontend et du backend :

```bash
./init.sh
```

> ℹ️ Si besoin : `chmod +x init.sh` pour le rendre exécutable

---

## 🔐 Configuration des variables d’environnement

Avant de lancer un environnement, assure-toi d’avoir créé les fichiers `.env` suivants :

| Dossier        | Fichier attendu     | Contenu requis                                           |
|----------------|---------------------|-----------------------------------------------------------|
| `db/`          | `.env`              | `POSTGRES_DB=pong`, `POSTGRES_USER=pong`, `POSTGRES_PASSWORD=pong` |
| `frontend/`    | `.env`              | `VITE_API_URL=http://localhost:4000/api`                  |
| `backend/`     | `.env`              | `DATABASE_URL=postgresql://pong:pong@db:5432/pong`, `JWT_SECRET`, `PORT=4000` |

Le mot de passe de `DATABASE_URL` doit correspondre à `POSTGRES_PASSWORD`.
Le volume `postgres_data` est distinct de l'ancien volume MySQL `db_data` :
le premier démarrage crée une base PostgreSQL vide. Les données MySQL ne sont
ni supprimées ni transférées automatiquement. Les variables `POSTGRES_*`
initialisent uniquement une nouvelle base ; les modifier ensuite ne change pas
les identifiants déjà enregistrés dans PostgreSQL.

---

## 🧪 Lancer en développement

```bash
docker compose -f docker-compose.dev.yml up --build
```

- 🔄 Hot reload activé  
- 🔗 Bind mounts utilisés  
- 🌐 Frontend : `http://localhost:3000`  
- ⚙️ Backend : `http://localhost:4000`

---

## 🚀 Lancer en production

```bash
docker compose -f docker-compose.yaml up --build
```

- Build optimisé  
- Frontend servi via **NGINX**  
- Variables d’environnement injectées dans le build

---

## Déployer sur Render (offres Free)

Le fichier `render.yaml` crée une base PostgreSQL 17 Free, une API Docker Free
et un frontend statique. **La base Free de Render expire après 30 jours** :
cette configuration convient à une démo, pas à un hébergement gratuit permanent.
Le backend Free se met en veille après une période d'inactivité.

1. Commiter et pousser les changements dans les trois dépôts : infra, backend
   et frontend. Les dossiers `backend/` et `frontend/` sont des dépôts séparés.
2. Dans Render, choisir **New → Blueprint**, connecter `thomasO82/Pong-infra`
   sur `main`, puis utiliser `render.yaml` et vérifier les offres Free affichées.
3. Créer le Blueprint. Render transmet automatiquement l'URL PostgreSQL au
   backend et l'URL publique du backend au build Vite. Les `.env` locaux ne sont
   pas à recopier dans Render. Le secret JWT est généré par Render.

Render déploie les prochains changements de `main` après la réussite de la CI.
Les workflows frontend/backend ne déclenchent plus le VPS ; son ancien workflow
SSH reste disponible uniquement en lancement manuel.

Documentation : [Blueprints](https://render.com/docs/blueprint-spec),
[limites des offres Free](https://render.com/docs/free).

---

## 🧹 Nettoyer l’environnement

```bash
docker compose -f docker-compose.dev.yml down -v
```

- Supprime les conteneurs et les volumes

---

## 🛠️ Prérequis

- [Docker](https://www.docker.com/)  
- [Docker Compose](https://docs.docker.com/compose/)  
- [WSL2](https://learn.microsoft.com/fr-fr/windows/wsl/install) ou une distribution Linux  
- `bash` (pour exécuter `init.sh`)

---

## 🛡️ Sécurité

- Les fichiers `.env` **ne doivent jamais être commités**  
- Ne publiez pas les secrets (identifiants DB, tokens) dans les dépôts  
- Limitez les privilèges des conteneurs (utilisateurs non-root, `cap_drop`, etc.)

---

## 📄 Licence

MIT — © Ri7
