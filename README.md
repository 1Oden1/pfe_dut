# ENT Salé — Espace Numérique de Travail

Plateforme ENT en **architecture microservices** : 8 services **FastAPI (Python)** et un frontend **Nginx**, conteneurisés avec **Docker** et déployés sur **Kubernetes (k3s)**.

Elle couvre l'authentification centralisée (Keycloak), le partage des cours, la structure pédagogique et l'emploi du temps, les notes et relevés, la messagerie, les notifications, l'administration et un assistant IA local (Ollama).

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Architecture](#architecture)
- [Structure du dépôt](#structure-du-dépôt)
- [Prérequis](#prérequis)
- [Déploiement sur k3s](#déploiement-sur-k3s)
- [Développement local (Docker Compose)](#développement-local-docker-compose)
- [Accès](#accès)
- [API](#api)
- [Configuration](#configuration)
- [Commandes utiles](#commandes-utiles)
- [Sécurité](#sécurité)

---

## Fonctionnalités

Quatre espaces, selon le rôle Keycloak de l'utilisateur :

| Espace         | Rôle Keycloak            | Principales fonctions                                                                 |
|----------------|--------------------------|---------------------------------------------------------------------------------------|
| **Étudiant**   | `etudiant`, `delegue`    | Consulter ses notes par semestre, demander un relevé ou un classement, télécharger les cours, messagerie, assistant IA |
| **Enseignant** | `enseignant`             | Déposer des cours, consulter les étudiants et classements d'une filière, demander des relevés, messagerie, assistant IA |
| **Admin**      | `admin`                  | Gérer les utilisateurs, la structure pédagogique (départements, filières, semestres, modules, salles, séances), saisir et publier les notes, traiter les demandes, journal d'audit |
| **Connexion**  | —                        | Authentification via `ms-auth` / Keycloak                                              |

---

## Architecture

```
                       ┌──────────────────────┐
   Navigateur ───────▶ │  Ingress (Traefik)   │
                       └──────────┬───────────┘
                                  ▼
                   ┌──────────────────────────────┐
                   │  frontend (Nginx)            │
                   │  pages statiques + /api/*    │
                   └──────────────┬───────────────┘
                                  │  reverse proxy
 ┌─────────┬───────────┬──────────┴──┬─────────────┬──────────┬──────────┬──────────────┬───────┐
 │ ms-auth │ ms-upload │ ms-download │ ms-calendar │ ms-notes │ ms-admin │ ms-messaging │ ms-ia │
 └────┬────┴─────┬─────┴──────┬──────┴──────┬──────┴────┬─────┴────┬─────┴──────┬───────┴───┬───┘
      ▼          ▼            ▼             ▼           ▼          ▼            ▼           ▼
  Keycloak   Cassandra     Cassandra      MySQL       MySQL     Keycloak     Cassandra    Ollama
             + MinIO       + MinIO      + RabbitMQ  + RabbitMQ  + proxies    + RabbitMQ   (llama3)
```

- **Authentification** : chaque service valide le JWT (RS256) émis par Keycloak.
- **Communication asynchrone** : `ms-calendar` et `ms-notes` publient des événements sur l'exchange RabbitMQ `ent.events`. `ms-messaging` les consomme (file `ms_messaging_queue`) pour générer les notifications.
- **Appels internes** : `ms-notes` interroge `ms-calendar`. `ms-admin` sert de façade (proxy) vers `ms-calendar` et `ms-notes`. Les routes `/internal` sont protégées par un token de service (`INTERNAL_TOKEN`).

### Microservices

| Service        | Rôle                                                                 | Stack principale                                   |
|----------------|----------------------------------------------------------------------|----------------------------------------------------|
| `frontend`     | Pages Login / Étudiant / Enseignant / Admin, reverse proxy `/api/*`  | Nginx 1.25, HTML / CSS / JavaScript                |
| `ms-auth`      | Login, refresh, logout, profil (`/me`)                               | FastAPI, python-jose, httpx                        |
| `ms-upload`    | Dépôt et suppression de fichiers de cours                            | FastAPI, Cassandra, MinIO                          |
| `ms-download`  | Liste des cours et génération de liens de téléchargement             | FastAPI, Cassandra, MinIO                          |
| `ms-calendar`  | Années, départements, filières, semestres, modules, salles, séances, emploi du temps | FastAPI, SQLAlchemy, Alembic, MySQL, aio-pika |
| `ms-notes`     | Étudiants, notes, publication, relevés et classements                | FastAPI, SQLAlchemy, Alembic, MySQL, aio-pika      |
| `ms-admin`     | Utilisateurs (API admin Keycloak), fichiers, audit, proxies          | FastAPI, Cassandra, MinIO, httpx                   |
| `ms-messaging` | Chat et notifications, consumer RabbitMQ, tâches planifiées          | FastAPI, Cassandra, aio-pika, APScheduler          |
| `ms-ia`        | Assistant conversationnel, avec réponses en streaming (SSE)          | FastAPI, httpx, Ollama                             |

Tous les microservices écoutent sur le **port 8000** et exposent **`/health`**.

### Infrastructure

| Composant  | Image                       | Usage                                           | Stockage |
|------------|-----------------------------|-------------------------------------------------|----------|
| MySQL      | `mysql:8.0`                 | Bases `keycloak`, `ent_calendar`, `ent_notes`   | 8 Gi     |
| Cassandra  | `cassandra:4.1`             | Keyspaces `ent_files`, `ent_messaging`          | 8 Gi     |
| RabbitMQ   | `rabbitmq:3.13-management`  | Bus d'événements (`ent.events`)                 | 4 Gi     |
| MinIO      | `minio/minio:latest`        | Stockage objet des cours (bucket `ent-courses`) | 20 Gi    |
| Keycloak   | `keycloak/keycloak:25.0`    | SSO, realm `ent-sale`, client `ent-backend`     | —        |

L'autoscaling **HPA** (seuil CPU à 70 %) est activé pour `ms-auth`, `ms-download`, `ms-notes` et `ms-messaging`.

---

## Structure du dépôt

```
.
├── frontend/
│   ├── login/  etudiant/  enseignant/  admin/   # index.html, app.js, style.css (+ ia-chat.js)
│   ├── nginx.conf                               # pages + reverse proxy /api/*
│   ├── Dockerfile
│   └── docker-compose.yml
├── ms-auth/
│   ├── app/            # main.py, routers/auth.py, keycloak.py, ...
│   ├── keycloak/realm-export.json
│   ├── mysql-init.sql
│   ├── Dockerfile
│   └── docker-compose.yml
├── ms-calendar/        # app/ + alembic/ (migrations)
├── ms-notes/           # app/ (routers admin, enseignant, etudiant, internal) + alembic/
├── ms-upload/          # app/ (routers/upload.py, storage.py)
├── ms-download/        # app/ (routers/download.py, storage.py)
├── ms-admin/           # app/ (users, fichiers, audit, calendar_proxy, notes_proxy)
├── ms-messaging/       # app/ (chat, notifications, rabbitmq, scheduler)
├── ms-ia/              # app/main.py
├── ent-k8s.yaml        # manifeste Kubernetes complet (namespace ent-sale)
├── setup.sh            # build + import k3s + déploiement
└── README.md
```

Chaque service Python suit la même organisation : `app/main.py` (application FastAPI), `config.py` (pydantic-settings), `auth.py` (validation JWT), `schemas.py`, `routers/`.

---

## Prérequis

- Linux avec [k3s](https://k3s.io/) installé (Traefik inclus)
- Docker
- `kubectl` configuré sur le cluster
- Droits `sudo` (import des images dans k3s)
- Ressources recommandées : **4 vCPU / 8 Go de RAM** au minimum. Ollama demande davantage selon le modèle.

---

## Déploiement sur k3s

### Installation automatisée

```bash
git clone https://github.com/<ton-pseudo>/<nom-du-depot>.git
cd <nom-du-depot>
chmod +x setup.sh
./setup.sh
```

Le script :

1. demande les mots de passe (MySQL, Keycloak, MinIO, RabbitMQ, token interne) ;
2. génère `ent-k8s-deployed.yaml` à partir de `ent-k8s.yaml` ;
3. construit les images `ent/<service>:latest` ;
4. les importe dans k3s (`k3s ctr images import`) ;
5. applique le manifeste ;
6. charge le realm Keycloak (`ms-auth/keycloak/realm-export.json`).

Le démarrage complet prend **3 à 5 minutes** :

```bash
watch kubectl get pods -n ent-sale
```

### Déploiement manuel

```bash
# 1. Copier le manifeste et remplacer les valeurs CHANGE_ME_*
cp ent-k8s.yaml ent-k8s-deployed.yaml

# 2. Construire et importer les images
for svc in frontend ms-auth ms-upload ms-download ms-calendar ms-notes ms-admin ms-messaging ms-ia; do
  docker build -t ent/$svc:latest ./$svc
  docker save ent/$svc:latest | sudo k3s ctr images import -
done

# 3. Déployer
kubectl apply -f ent-k8s-deployed.yaml

# 4. Charger le realm Keycloak puis redémarrer Keycloak
kubectl create configmap keycloak-realm-config \
  --from-file=realm-export.json=./ms-auth/keycloak/realm-export.json \
  -n ent-sale --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart statefulset/keycloak -n ent-sale
```

### Assistant IA

`ms-ia` attend **Ollama** à l'adresse `http://ollama:11434` avec le modèle `llama3`. Ollama n'est pas inclus dans `ent-k8s.yaml` : il faut le déployer séparément dans le namespace `ent-sale`.

---

## Développement local (Docker Compose)

Chaque service possède son propre `docker-compose.yml`. Les conteneurs utilisent les noms `ent_<service>` (`ent_ms_auth`, `ent_mysql`, `ent_keycloak`, `ent_ollama`, …).

```bash
cd ms-notes
docker compose up --build
```

La documentation interactive de chaque service est disponible sur `http://localhost:<port>/docs` (Swagger, généré par FastAPI).

---

## Accès

| Service             | URL                                 |
|---------------------|-------------------------------------|
| ENT                 | `http://<IP_SERVEUR>/login/`        |
| Console Keycloak    | `http://<IP_SERVEUR>:8080/admin/`   |

Le realm importé contient des comptes de test : `admin-ent`, `enseignant1` et `etudiant1`.

Accès aux consoles d'administration par port-forward :

```bash
kubectl port-forward svc/keycloak     8080:8080   -n ent-sale
kubectl port-forward svc/ent-minio    9001:9001   -n ent-sale
kubectl port-forward svc/ent-rabbitmq 15672:15672 -n ent-sale
```

---

## API

Le frontend expose toutes les API sous `/api/*`. Nginx réécrit ensuite les chemins vers chaque service :

| Préfixe public     | Service        | Chemin interne        | Exemples d'endpoints                                           |
|--------------------|----------------|-----------------------|----------------------------------------------------------------|
| `/api/auth/`       | `ms-auth`      | `/auth/`              | `POST /login`, `POST /refresh`, `POST /logout`, `GET /me`      |
| `/api/upload/`     | `ms-upload`    | `/api/v1/upload/`     | `POST /`, `DELETE /{file_id}`                                  |
| `/api/download/`   | `ms-download`  | `/api/v1/download/`   | `GET /`, `GET /my`, `GET /{file_id}`                           |
| `/api/calendar/`   | `ms-calendar`  | `/api/v1/calendar/`   | `GET /filieres/{id}/semestres`, `GET /emploi-du-temps/{id}`    |
| `/api/notes/`      | `ms-notes`     | `/api/v1/notes/`      | `GET /etudiant/notes/{semestre_id}`, `POST /admin/notes`       |
| `/api/admin/`      | `ms-admin`     | `/api/v1/admin/`      | `GET /users`, `GET /audit`, `GET /fichiers`                    |
| `/api/messaging/`  | `ms-messaging` | `/api/v1/messaging/`  | `/chat/...`, `/notifications/...`                              |
| `/api/ia/`         | `ms-ia`        | `/api/v1/ia/`         | `POST /chat`, `POST /chat/stream` (SSE), `GET /models`         |

Taille maximale d'upload : 50 Mo côté service (`MAX_FILE_SIZE_MB`), 100 Mo côté Nginx.

---

## Configuration

La configuration Kubernetes est centralisée dans `ent-k8s.yaml` :

- **Secret `ent-credentials`** : mots de passe et clés (MySQL, Keycloak, MinIO, RabbitMQ, `INTERNAL_TOKEN`).
- **ConfigMap `ent-config`** : paramètres non sensibles (URL Keycloak, realm, hôtes des bases, bucket, URL inter-services, modèle Ollama).
- **ConfigMap `mysql-init`** : création des bases et des droits au premier démarrage.

Les schémas MySQL de `ms-calendar` et `ms-notes` sont versionnés avec **Alembic** (`alembic/versions/`).

---

## Commandes utiles

```bash
kubectl get all -n ent-sale                          # état général
kubectl logs -f deploy/ms-notes -n ent-sale          # logs d'un service
kubectl rollout restart deploy/ms-notes -n ent-sale  # redémarrer après rebuild
kubectl get hpa -n ent-sale                          # autoscaling
kubectl delete namespace ent-sale                    # tout supprimer
```

---

## Sécurité

- `ent-k8s-deployed.yaml` et les fichiers `.env` contiennent des secrets en clair : ils sont exclus par `.gitignore` et ne doivent pas être versionnés.
- Keycloak tourne en mode `start-dev`, sans TLS : cette configuration convient à une démonstration, pas à la production.
- `setup.sh` fixe `KEYCLOAK_CLIENT_SECRET` à `changeme` : remplace-le par le secret réel du client `ent-backend`.
