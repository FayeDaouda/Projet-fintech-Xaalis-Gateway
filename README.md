# Xaalis Gateway

[![CI](https://github.com/FayeDaouda/Projet-fintech-Xaalis-Gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/FayeDaouda/Projet-fintech-Xaalis-Gateway/actions/workflows/ci.yml)

Passerelle de paiement mobile money multi-opérateurs (Go Pay, Teranga Money, Ndiaga Cash) :
une seule API pour le marchand, routage et bascule entre opérateurs, grand livre en partie
double, webhooks signés, rapprochement quotidien et règlement T+1.

> Projet pédagogique : les opérateurs sont simulés, aucun argent réel ne circule.

## Démarrage en une commande

Prérequis : Docker (avec Compose v2).

```bash
docker compose up --build
```

Les migrations sont appliquées automatiquement par le service `migrate` avant le démarrage
de l'API et du worker. Aucun fichier `.env` n'est nécessaire en local.

| Service | Rôle | URL |
|---|---|---|
| `api` | API publique (REST, GraphQL, SSE) | http://localhost:8000 — docs : `/docs` |
| `worker` | Outbox, webhooks, expiration, rapprochement, règlement | — |
| `operators` | Simulateur des trois opérateurs | http://localhost:8100 |
| `merchant-demo` | Marchand de démonstration : **console web** et réception des webhooks | http://localhost:8200 |
| `risk` | Scoring de risque **gRPC** (bonus), interne : appelé par le worker, deadline 150 ms | — (aucun port publié) |
| `db` | PostgreSQL 16 | `localhost:5432` |
| `redis` | Limitation de débit, état des disjoncteurs | `localhost:6379` |
| `grafana` | Tableau de bord d'exploitation provisionné (bonus) | http://localhost:3000 |
| `jaeger` | Traces OpenTelemetry de bout en bout (bonus) | http://localhost:16686 |
| `prometheus` | Collecte des métriques de l'API et du worker | http://localhost:9090 |

## Console web

Ouvrez **http://localhost:8200** une fois la pile démarrée : une console complète, sans
aucune configuration (le marchand « Maison Sandaga » est créé automatiquement par l'API
d'administration, son endpoint de webhooks enregistré).

| Écran | Ce qu'on y voit |
|---|---|
| **Centre de contrôle** | Carte animée du parcours de chaque paiement (API, outbox, worker, anti-fraude, opérateur, callback, grand livre, webhook), fil d'activité, indicateurs du jour, paiements de démonstration |
| **Boutique** | Panier, paiement Mobile Money, suivi en direct par SSE jusqu'au reçu (opérateur choisi, commission, net, webhook reçu) |
| **Vue d'ensemble** | Revenus, volumes par jour et par opérateur, taux de succès (GraphQL), soldes et virement |
| **Paiements** | Liste filtrable, historique des transitions, remboursement partiel ou total |
| **Webhooks** | Événements reçus et vérifiés, panne simulée du marchand, relances, dead letter, rejeu |
| **Rapprochement & T+1** | Relevés piégés, écarts détectés face aux anomalies injectées, règlement, santé du grand livre |
| **Grand livre** | Journal comptable en débit / crédit, transaction par transaction, et somme de toutes les écritures (toujours 0) |
| **Simulateur opérateurs** | Panne d'un opérateur (bascule), mode présentation (callbacks en 1,5 s, sans aléa) |

Chaque écran s'ouvre sur une présentation (ce que l'on voit, ce qui tourne dessous) ; la
palette <kbd>⌘K</kbd> donne accès à tous les écrans et aux actions de démonstration.
Le navigateur ne détient aucun secret : il parle au serveur du marchand, qui signe et relaie
vers la passerelle ([ADR 0012](docs/adr/0012-console-web-du-marchand-de-demonstration.md)).
Thème clair ou sombre, utilisable sur mobile.

## Comptes de démonstration

Créés automatiquement par le service `migrate` (idempotent : relancer ne recrée rien).

| Compte | Identifiants |
|---|---|
| Administrateur | `admin@xaalis.example` / `dev-only-admin-password` (surchargeable par `XAALIS_SEED_ADMIN_PASSWORD`) |
| Marchand « Boutique Démo Dakar » | clés de **test** affichées **une seule fois** au premier démarrage : `docker compose logs migrate \| grep seed_demo` |

Pour des clés de démo stables (vidéo, tests manuels), renseignez
`XAALIS_DEMO_TEST_PUBLISHABLE_KEY` et `XAALIS_DEMO_TEST_SECRET_KEY` dans `.env`
**avant** le premier démarrage. Aucune clé n'est versionnée dans le dépôt.

## Authentification

| Appelant | En-têtes | Obtention |
|---|---|---|
| Administrateur | `Authorization: Bearer <JWT>` | `POST /v1/admin/auth/token` `{"email", "password"}` |
| Marchand (serveur à serveur) | `Authorization: Bearer sk_test_…` | renvoyée une fois par `POST /v1/admin/merchants` |
| Page de paiement (navigateur) | `Authorization: Bearer pk_test_…` | idem (lecture seule) |
| Remboursement, virement | clé secrète **+** `X-Xaalis-Timestamp` **+** `X-Xaalis-Signature` | voir ci-dessous |

Les environnements test et live sont étanches : une clé `sk_test_…` ne voit jamais un objet
live (et inversement), et répond 404 plutôt que 403 pour ne rien révéler (XG-12).

**Signature des requêtes sensibles** : `HMAC-SHA-256(clé_secrète, f"{timestamp}.{corps_brut}")`
en hexadécimal, horodatage Unix en secondes, tolérance ±300 s. Le corps signé doit être
exactement celui envoyé, octet pour octet.

```python
import hashlib, hmac, json, time, httpx

secret = "sk_test_…"
body = json.dumps({"payment_intent": "pi_…", "amount": 1000}).encode()
ts = int(time.time())
signature = hmac.new(secret.encode(), f"{ts}.".encode() + body, hashlib.sha256).hexdigest()
httpx.post(
    "http://localhost:8000/v1/refunds",
    content=body,
    headers={
        "Authorization": f"Bearer {secret}",
        "Content-Type": "application/json",
        "Idempotency-Key": "refund-cmd-42",
        "X-Xaalis-Timestamp": str(ts),
        "X-Xaalis-Signature": signature,
    },
)
```

## Conventions de l'API

- **Erreurs** : toujours `application/problem+json` (RFC 9457) avec un `code` stable :
  `invalid_transition` (409), `idempotency_key_reused` (422), `idempotency_key_required` (400),
  `payer_processing_limit` (409, XG-14), `intent_expired` (409), `rate_limited` (429 +
  `Retry-After`), `validation_error` (422), `not_found` (404)…
- **Idempotence** : en-tête `Idempotency-Key` obligatoire sur la création et la confirmation
  d'intent, le remboursement et le virement. Rejouer la même clé avec le même corps renvoie
  la réponse initiale à l'octet près avec `Idempotent-Replayed: true` ; un corps différent
  renvoie 422. Clés conservées 24 h ([ADR 0005](docs/adr/0005-idempotence-des-requetes.md)).
- **Pagination** : par curseur, `?limit=` (100 au maximum) et `?starting_after=<id>` ; la
  réponse contient `has_more` et `next_cursor`.
- **Montants** : entiers en XOF (pas de décimales). **Numéros** : `+2217XXXXXXXX` en entrée,
  toujours masqués en sortie (`+221 77 *** ** 12`).
- **Limites** (XG-13) : 100 requêtes/min par clé, 20 créations d'intent/min par payeur.

## Webhooks : guide du marchand

1. Enregistrer une URL : `POST /v1/webhook-endpoints` `{"url": "...", "events": ["payment.succeeded", "refund.succeeded"]}`.
   La réponse contient le **secret** (`whsec_…`), affiché une seule fois. En live : HTTPS
   obligatoire, adresses privées interdites.
2. **Vérifier chaque envoi** : `X-Xaalis-Signature: t=<ts>,v1=<hex>` où
   `hex = HMAC-SHA-256(secret, f"{ts}.{corps_brut}")`. Rejeter si la signature diffère
   (comparaison en temps constant) ou si `|maintenant − ts| > 300 s`.
3. **Répondre 2xx en moins de 5 s**, puis traiter de façon asynchrone. Sinon : 8 tentatives
   sur ≈ 24 h (1 min, 5 min, 30 min, 2 h, 4 h, 7 h, 10 h, ±20 %), puis dead letter ;
   `POST /v1/webhook-events/{id}/replay` renvoie un événement, `GET /v1/webhook-events/{id}`
   montre l'état des livraisons.
4. **Dédupliquer par `id`** (`evt_…`, aussi dans `X-Xaalis-Event-Id`) : la livraison est
   « au moins une fois ».
5. **L'ordre n'est pas garanti.** Un `payment.processing` peut arriver après le
   `payment.succeeded`. Règles à appliquer :
   - ne jamais faire régresser un statut : comparer le `created_at` de l'événement à celui
     du dernier traité pour le même objet et ignorer le plus ancien ;
   - les états finaux (`succeeded`, `failed`, `refunded`…) l'emportent sur les intermédiaires ;
   - en cas de doute, relire l'état de référence : `GET /v1/payment-intents/{id}`.

   Le service `merchant-demo` applique exactement ces règles ; ses événements reçus sont
   visibles sur http://localhost:8200/events (`POST /_fail` le met en panne pour la démo).

**Rotation** : `POST /v1/api-keys/rotate` renvoie une nouvelle clé secrète ; l'ancienne reste
valide 24 h.

## Simulateur d'opérateurs et chaos

Le service `operators` (port 8100) simule Go Pay (77, 78), Teranga Money (76, 70) et
Ndiaga Cash (75, 77) avec leurs latences, taux d'échec et formats de callback. Pour la
démonstration et les tests manuels :

```bash
# Panne de Ndiaga Cash pendant 2 minutes : les paiements 77 basculent vers Go Pay
curl -X POST localhost:8100/_chaos -H 'Content-Type: application/json' \
     -d '{"operator": "ndiaga", "outage_seconds": 120}'

# Autres réglages : taux d'échec, latence du callback (ms), doublons, réponse lente
curl -X POST localhost:8100/_chaos -H 'Content-Type: application/json' \
     -d '{"operator": "teranga", "failure_rate": 0.5, "latency_ms": [100, 200], "duplicate_rate": 1}'

curl localhost:8100/_chaos             # état courant
curl -X DELETE localhost:8100/_chaos   # retour au comportement nominal
```

Fenêtres de panne périodiques de Ndiaga Cash : `XAALIS_SIM_NDIAGA_OUTAGE_EVERY_SECONDS` et
`XAALIS_SIM_NDIAGA_OUTAGE_DURATION_SECONDS` (désactivées par défaut).

## Scoring de risque (gRPC, bonus)

Avant le premier débit, le worker fait évaluer chaque paiement par le service interne
`risk` (contrat [`proto/xaalis/risk/v1/risk.proto`](proto/xaalis/risk/v1/risk.proto)),
avec une **deadline de 150 ms**. Score entier de 0 à 1000 ‰ et raisons stables, visibles
dans le champ `risk` de l'intent ; un refus fait échouer le paiement **avant tout débit**.

Si le service est en panne ou trop lent : jusqu'à 100 000 XOF le paiement continue (tracé
`source: fallback`), au-delà il attend le retour du service, au plus jusqu'à l'expiration
de 15 min ([ADR 0013](docs/adr/0013-scoring-de-risque-grpc.md)).

```bash
# Refus : le 77 000 00 00 est sur la liste noire de démonstration
# Repli : arrêter le service, puis payer
docker compose stop risk
# Deadline : service ralenti à 400 ms
XAALIS_RISK_LATENCY_MS=400 docker compose up -d risk
```

## Observabilité : traces OpenTelemetry et Grafana (bonus)

- **Grafana**, http://localhost:3000 : le tableau de bord « Xaalis — exploitation » s'ouvre
  directement (lecture anonyme). Il montre le débit et la latence p95 par route face au seuil de
  150 ms, les intents par statut, les disjoncteurs, les webhooks en attente et en dead letter,
  les écarts de rapprochement, ainsi que les décisions et la durée du scoring gRPC.
- **Jaeger**, http://localhost:16686 : une **trace unique** suit un paiement à travers l'API,
  l'outbox, le worker, le scoring gRPC, l'opérateur, son callback et le webhook reçu par le
  marchand. Le contexte de trace traverse l'outbox dans la même transaction que l'événement
  ([ADR 0014](docs/adr/0014-traces-opentelemetry-et-grafana.md)).
- Chaque log JSON émis pendant une requête porte son `trace_id` : on passe du log à la trace.

Le tableau de bord est généré par `scripts/build_dashboard.py` (vérifié en CI). Pour
désactiver les traces : `XAALIS_OTEL_ENABLED=false`.

## Rapprochement, règlement T+1 et virements

```bash
# 1. Rapprocher une date (relevés récupérés auprès du simulateur), traité par le worker
curl -X POST localhost:8000/v1/admin/reconciliations -H "Authorization: Bearer $ADMIN_JWT" \
     -H 'Content-Type: application/json' -d '{"date": "2026-11-27"}'
# … ou rapprocher un relevé fourni (CSV brut)
curl -X POST "localhost:8000/v1/admin/reconciliations?date=2026-11-27&operator=gopay" \
     -H "Authorization: Bearer $ADMIN_JWT" -H 'Content-Type: text/csv' --data-binary @releve.csv

# 2. Rapport d'écarts, en JSON ou en CSV
curl "localhost:8000/v1/admin/reconciliations/2026-11-27" -H "Authorization: Bearer $ADMIN_JWT"
curl "localhost:8000/v1/admin/reconciliations/2026-11-27?format=csv" -H "Authorization: Bearer $ADMIN_JWT"

# 3. Règlement T+1 : seuls les paiements rapprochés sans écart passent en « available ».
#    Refusé le jour même (409 settlement_too_early). « as_of » simule la date courante
#    pour la démo, interdit en production.
curl -X POST localhost:8000/v1/admin/settlements -H "Authorization: Bearer $ADMIN_JWT" \
     -H 'Content-Type: application/json' -d '{"date": "2026-11-27", "as_of": "2026-11-28"}'
```

Chaque nuit, le worker rapproche la veille (heure de Dakar) puis règle ce qui est
rapproché. `POST /v1/payouts` (signé HMAC, `Idempotency-Key`) vire tout le solde
`available`. Exemple complet : [docs/reconciliation-sample/](docs/reconciliation-sample/).

## Temps réel et tableau de bord

**SSE** (page de paiement, clé publique) — un événement `status_changed` par changement
d'état ; reprise automatique après coupure grâce à `Last-Event-ID` :

```bash
curl -N localhost:8000/v1/payment-intents/pi_…/stream -H "Authorization: Bearer pk_test_…"
```

```js
// côté navigateur, avec une bibliothèque SSE autorisant l'en-tête Authorization
source.addEventListener("status_changed", (e) => afficher(JSON.parse(e.data).status));
```

**GraphQL** (`POST /graphql`, clé secrète, lecture seule ; GraphiQL hors production) :

```graphql
{
  paymentIntents(status: SUCCEEDED, operator: GOPAY, first: 20) {
    nodes { id amount payerPhone refunds { amount } history { toStatus } }
    hasNextPage endCursor
  }
  dailyVolumes(dateFrom: "2026-11-01", dateTo: "2026-11-30") { date operator succeeded volume }
  successRates(dateFrom: "2026-11-01", dateTo: "2026-11-30") { operator successRatePermille }
  revenue(dateFrom: "2026-11-01", dateTo: "2026-11-30") { gross fees refunded net }
}
```

## Variables d'environnement

Voir [`.env.example`](.env.example). Toutes sont préfixées par `XAALIS_`.

| Variable | Défaut (développement) | Rôle |
|---|---|---|
| `XAALIS_ENVIRONMENT` | `development` | `production` refuse les secrets `dev-only-*` |
| `XAALIS_DATABASE_URL` | PostgreSQL du compose | DSN `postgresql+asyncpg://…` |
| `XAALIS_REDIS_URL` | Redis du compose | |
| `XAALIS_API_KEY_PEPPER` | `dev-only-…` (≥ 32 car.) | Pepper du hachage des clés d'API |
| `XAALIS_JWT_SECRET` | `dev-only-…` (≥ 32 car.) | Signature des JWT administrateur (HS256) |
| `XAALIS_SEED_ADMIN_PASSWORD` | `dev-only-admin-password` | Mot de passe du compte admin de démo |
| `XAALIS_DEMO_TEST_*_KEY` | vide (générées) | Clés de test imposées pour le marchand de démo |
| `XAALIS_OPERATOR_SECRET_{GOPAY,TERANGA,NDIAGA}` | `dev-only-…` | Secrets de signature des callbacks, partagés avec le simulateur |
| `XAALIS_BREAKER_FAILURE_THRESHOLD` / `_COOLDOWN_SECONDS` | `5` / `30` | Disjoncteur par opérateur |
| `XAALIS_WEBHOOK_ENCRYPTION_KEY` | `dev-only-…` | Chiffrement des secrets d'endpoints au repos |
| `XAALIS_WEBHOOK_RETRY_SCHEDULE_SECONDS` | `[60,300,1800,7200,14400,25200,36000]` | Délais entre tentatives ; démo : `[2,2,2,2,2,2,2]` |
| `XAALIS_RISK_FAIL_OPEN_MAX_AMOUNT` | `100000` | Repli du scoring : plafond de l'acceptation sans score (ADR 0013) |
| `XAALIS_RISK_BLOCKLIST` / `XAALIS_RISK_LATENCY_MS` | `["+221770000000"]` / `0` | Service `risk` : liste noire, latence injectée (démo) |
| `XAALIS_OTEL_ENABLED` / `XAALIS_OTEL_SAMPLE_PERMILLE` | `true` (compose) / `1000` | Traces OpenTelemetry, échantillonnage en ‰ |
| `GRAFANA_ADMIN_PASSWORD` | `dev-only-…` | Compte admin de Grafana (la lecture est anonyme) |
| `XAALIS_LOG_LEVEL` | `INFO` | |

## Développement

Prérequis : [uv](https://docs.astral.sh/uv/) et Docker (les tests démarrent PostgreSQL et
Redis via Testcontainers).

```bash
uv sync                      # environnement virtuel + dépendances verrouillées
uv run ruff check .          # lint
uv run ruff format --check . # format
uv run mypy                  # typage strict
uv run pytest --cov          # tests (PostgreSQL réel) + couverture ≥ 85 %
uv run pytest tests/unit     # tests unitaires seuls, sans Docker
```

## Contrat d'API (OpenAPI + Schemathesis)

Le contrat publié sur `/openapi.json` est versionné dans [`openapi.json`](openapi.json) ; la
CI échoue s'il n'est pas à jour (`uv run python scripts/export_openapi.py`). Il est vérifié
par Schemathesis avec **toutes** ses vérifications, contre la pile Docker réelle :

```bash
docker compose up -d --build
./scripts/schemathesis.sh http://localhost:8000 100   # JWT admin et clé marchand obtenus automatiquement
```

Le hook [`tests/contract/schemathesis_hooks.py`](tests/contract/schemathesis_hooks.py) se
comporte comme un client correct : bonne authentification par route, `Idempotency-Key`
unique, signature HMAC des remboursements et virements. Résultat : 0 erreur 500, 0 écart de
contrat (≈ 4 000 cas, phases Examples, Coverage, Fuzzing et Stateful), avec ou sans
limitation de débit.

Points de contrat notables :

- toute erreur est `application/problem+json`, y compris 400/413/422 du framework ;
- un nombre JSON entier comme `1420.0` est un entier (JSON Schema) : accepté et stocké en
  `int` exact ; `1420.5`, `"1420"` et `true` sont refusés ;
- les caractères non stockables en UTF-8/PostgreSQL (`\u0000`, demi-paires UTF-16) sont
  remplacés par `U+FFFD` à l'entrée, longueur préservée ;
- corps limités à 1 Mio (5 Mio pour `POST /v1/admin/reconciliations/statements`) : 413 ;
- une `Idempotency-Key` manquante vaut 400 **avant** toute authentification ou limite de débit.

## Test de charge

```bash
docker compose up -d --build
scripts/loadtest.sh 200 2m 200   # 200 utilisateurs à 1 création/s, 2 minutes, pool de 200 marchands
```

Résultat sur la machine de développement : **200 créations/s soutenues, 0 erreur**, p95
670 ms (objectif 150 ms non atteint sur cette machine). Analyse complète du goulot,
hypothèses testées et pistes : [docs/load-test.md](docs/load-test.md). Mesuré avant l'ajout
des traces : pour comparer à l'identique, `XAALIS_OTEL_ENABLED=false docker compose up -d`.

## Vidéo de démonstration

**▶ [Regarder la démonstration sur YouTube](https://youtu.be/3oqe8eBeIf0)** (4 min 52, sous-titrée en français).

| Temps | Étape |
|---|---|
| 0:00 | Centre de contrôle : 5 paiements traversent la plateforme (carte en direct) |
| 0:45 | Boutique : paiement suivi en temps réel par SSE, reçu |
| 1:04 | Panne de Ndiaga Cash et bascule automatique vers Go Pay |
| 1:50 | Remboursement partiel signé HMAC et idempotent |
| 2:22 | Grand livre en partie double |
| 2:37 | Webhooks : 8 relances, dead letter, rejeu |
| 3:32 | Rapprochement avec écarts et règlement T+1 |
| 4:10 | Bilan (GraphQL, grand livre) puis bonus Grafana |

Le scénario imposé (SSE, panne et bascule, remboursement partiel, dead letter et rejeu,
rapprochement avec écarts, règlement T+1) se joue dans la [console web](#console-web), ou
par un script, rejouable à volonté :

```bash
docker compose down -v
XAALIS_WEBHOOK_RETRY_SCHEDULE_SECONDS='[2,2,2,2,2,2,2]' docker compose up -d --build
scripts/demo.sh        # pause avant chaque étape ; guide de tournage : docs/demo.md
```

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — modules et dépendances
- [docs/adr/](docs/adr/) — décisions d'architecture
- [AI_USAGE.md](AI_USAGE.md) — déclaration d'usage des assistants IA

## Limites connues

- **Latence sous charge** : p95 de 670 ms à 200 créations/s sur un portable où toute la pile
  et le générateur de charge partagent 8 cœurs sous virtualisation ([docs/load-test.md](docs/load-test.md)).
- **Remboursements synchrones** : réputés réussis immédiatement ; un vrai reversement
  passerait par l'outbox et l'opérateur, comme les débits ([ADR 0008](docs/adr/0008-remboursements-et-solde-marchand.md)).
- **Relevés du simulateur en mémoire** : un redémarrage du service `operators` efface les
  charges de la journée (le rapprochement d'un relevé fourni en CSV n'est pas concerné).
- **Rotation du pepper** non prise en charge : changer `XAALIS_API_KEY_PEPPER` invalide toutes
  les clés existantes ([ADR 0004](docs/adr/0004-hachage-des-cles-et-des-mots-de-passe.md)).
- **Rôle PostgreSQL unique** : l'application utilise le propriétaire du schéma ; un rôle
  restreint (`SELECT, INSERT` sur le grand livre) renforcerait l'immutabilité garantie par
  les triggers ([ADR 0001](docs/adr/0001-modele-du-grand-livre.md)).
- **Révocation d'une clé** : jusqu'à 5 s de délai (cache par processus, configurable,
  `XAALIS_API_KEY_CACHE_SECONDS=0` pour le désactiver).
- **Bonus non réalisés** : scoring gRPC, traces OpenTelemetry et tableau de bord Grafana.
