# Lab6-LOG430 – Saga Orchestrée et Machine d'État

## 1. Brève description de l'application

Ce projet met en œuvre une Saga orchestrée synchrone pour coordonner la création de commande entre plusieurs microservices. Il fournit :
- un service `service-orchestrateur` central qui pilote les étapes (stock → paiement → confirmation),
- une machine d'état persistée pour suivre l'avancement et l'état final des commandes,
- des mécanismes de compensation (ex.: libération du stock, annulation de paiement) en cas d'échec,
- de l'observabilité avec Prometheus et un dashboard Grafana dédié aux sagas.

L’architecture repose sur **Node.js/Express** (par service), **Sequelize**/**PostgreSQL** (une BD par service), et s’exécute avec **Docker Compose**.

---

## 2. Instructions d’exécution

### 2.1 Cloner le dépôt
```bash
git clone https://github.com/ChawkiBenzeghiba/Lab6-LOG430.git
cd Lab6-LOG430
```

### 2.2 Lancer l’architecture microservices
```bash
cd microservices
docker-compose up --build -d
```

### 2.3 Accès aux services
- API Gateway : `http://localhost:3000`
- Service Orchestrateur : `http://localhost:3010` (health: `/health`, métriques: `/metrics`)
- Prometheus : `http://localhost:9090`
- Grafana : `http://localhost:3009` (admin / admin)
- Frontend (optionnel) : `http://localhost:8080`

### 2.4 API – démarrer une saga de commande (via Gateway)
```bash
curl -X POST http://localhost:3000/api/orchestrateur/commande \
  -H "Content-Type: application/json" \
  -d '{
    "commandeId": "cmd-001",
    "produits": [{"produitId": "1", "quantite": 2}],
    "montant": 100.00,
    "methodePaiement": "carte",
    "clientId": "1"
  }'
```
Endpoints utiles (via Gateway):
- Démarrer une saga: `POST /api/orchestrateur/commande`
- Récupérer une saga: `GET /api/orchestrateur/:sagaId`
- Statistiques: `GET /api/orchestrateur/stats/statistiques`
- Sagas récentes: `GET /api/orchestrateur/stats/recentes?limit=10`

---

## 3. Structure du projet
```plaintext
.
├── docs/
│   └── ADR/                            # Architecture Decision Records (Labo 6)
├── microservices/
│   ├── api-gateway/                    # API Gateway (reverse proxy + CORS + métriques)
│   ├── service-orchestrateur/          # NOUVEAU: orchestration de saga + métriques
│   ├── service-stock/                  # + endpoints: verifier, reserver, liberer
│   ├── service-ventes/                 # + endpoints: paiement, annuler
│   ├── service-commandes/              # + endpoint: PUT /:id/etat
│   ├── grafana/
│   │   └── dashboards/                 # Dashboard Grafana (saga)
│   ├── prometheus.yml                  # Scrape api-gateway + orchestrateur
│   ├── docker-compose.yml              # Orchestration complète
│   └── test-saga.sh                    # Script de test des scénarios
├── Dockerfile
├── package.json
└── README.md                           # Documentation du laboratoire
```

## 4. Choix techniques

- **Langage** : JavaScript (Node.js)
- **Framework** : Express
- **ORM** : Sequelize (1 BD PostgreSQL par service)
- **Conteneurisation** : Docker & Docker Compose
- **Orchestration métier** : Saga orchestrée synchrone (orchestrateur dédié)
- **API Gateway** : centralisation du routage et exposition unifiée
- **Observabilité** : Prometheus (metrics) + Grafana (dashboard sagas)
- **Logs** : winston (JSON + console)

---

## 5. Tests

Un script permet de valider les principaux scénarios de saga :
```bash
cd microservices
# Saga complète réussie
./test-saga.sh success
# Échec de vérification du stock (saga ANNULEE)
./test-saga.sh stock-fail
# Échec de paiement (saga ANNULEE + compensations)
./test-saga.sh payment-fail
```
Chaque scénario crée une saga, attend sa terminaison, puis vérifie l’état et affiche les statistiques.

---

## 6. Observabilité (Prometheus & Grafana)

- Métriques orchestrateur: `http://localhost:3010/metrics`
  - `saga_total{etat_final}`
  - `saga_duration_seconds{etat_final}` (Histogram)
  - `saga_step_duration_seconds{etape}`
  - `compensation_total{type}`
- Targets Prometheus: `http://localhost:9090/targets` (api-gateway, service-orchestrateur)
- Dashboard Grafana: import automatique depuis `microservices/grafana/dashboards/saga-dashboard.json`
  - Une capture d’écran est disponible dans `microservices/grafana/dashboards/` (fichier image fourni).

---

## 7. Notes

- Les identifiants de commande générés par les tests sont des UUID; la mise à jour d’état côté `service-commandes` n’est effectuée que si l’ID est entier (adaptation pour compatibilité du modèle). L’état final de la saga est néanmoins correctement persisté et visible via l’orchestrateur.
- Les services (hors orchestrateur et API Gateway) n’exposent pas `/metrics` dans ce labo; seules les métriques nécessaires à l’analyse des sagas sont scrappées.



