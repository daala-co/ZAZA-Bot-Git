# ATLAS Intelligence — Rapport d'audit Phase 0

**Date :** 10 décembre 2026
**Périmètre :** audit de l'environnement, des bibliothèques et des sources de données, avant d'écrire du code.
**Statut :** à valider. Aucune ligne de code de la plateforme n'a été écrite.

Ce rapport distingue trois niveaux de preuve :

- **[vérifié]** : constaté ici même, par une commande exécutée pendant l'audit.
- **[doc]** : tiré de la documentation officielle ou d'une source publique consultée pendant l'audit, mais pas testé.
- **[estimation]** : hypothèse de travail à confirmer.

---

## 0. Alerte de sécurité : à traiter avant toute chose

**[vérifié]** Le dépôt `daala-co/zaza-bot-git` est **public**. Il contient depuis le 22 avril 2025 (commit `969ee71`) un fichier `.env` qui contient trois valeurs non vides :

| Variable | Longueur | Ce que c'est |
|---|---|---|
| `TELEGRAM_TOKEN` | 46 car. | Jeton du bot Telegram |
| `BINANCE_API_KEY` | 64 car. | Clé API Binance |
| `BINANCE_SECRET_KEY` | 64 car. | Secret API Binance |

Les valeurs n'ont été ni affichées ni copiées pendant l'audit. Il faut toutefois les considérer comme **compromises**, car des robots parcourent en permanence GitHub à la recherche de ce type de secret.

**Actions à faire par toi (je ne peux pas les faire) :**

1. **Binance** : supprimer la clé API immédiatement (Gestion des API), puis consulter l'historique des ordres, des retraits et des connexions depuis avril 2025.
2. **Telegram** : révoquer le jeton via @BotFather (`/revoke`) et en générer un nouveau. Il faudra ensuite mettre à jour la variable sur Railway.
3. Décider si l'historique Git doit être purgé (voir la question H2). Retirer le fichier du dernier commit **ne suffit pas** : le secret reste dans l'historique public.

Sur la branche de travail, le fichier n'est plus suivi par Git et un `.gitignore` a été ajouté. C'est une mesure d'hygiène, pas une correction : seule la révocation protège réellement.

Cet incident illustre exactement le risque que le brief veut éliminer. Il justifie la règle « aucun secret d'exchange dans le périmètre de la plateforme » dès la Phase 1.

---

## 1. Environnement analysé

### 1.1 Ce conteneur de développement (cloud) [vérifié]

| Élément | Constat |
|---|---|
| Système | Linux x86_64, 4 vCPU, 15 Go RAM, ~60 Go disque libre |
| Python | 3.13.18 |
| uv | 0.11.32 |
| Node / npm | 22.23 / 10.9 |
| PostgreSQL (client) | 16.15 |
| Docker | Client installé, **pas de démon** : `docker compose` ne peut pas tourner ici |
| Réseau | Restreint. Les registres de paquets (PyPI, npm) sont accessibles. **Les 20 points d'accès de données testés sont bloqués par le proxy** (Kraken, Coinbase, Binance, Coin Metrics, Mempool, FRED, SEC, DefiLlama, GDELT, Farside, Dune, etc.) |

**Conséquence.** Ce conteneur convient pour écrire le code, résoudre les dépendances, exécuter les tests unitaires et l'analyse statique. Il ne peut **ni collecter de données réelles, ni lancer Docker Compose**. Pour la Phase 2, il faut soit autoriser les hôtes de données dans cet environnement, soit développer sur ton Mac (question H4).

### 1.2 Ton Mac

Je n'ai pas pu l'inspecter : aucune machine n'est connectée à cette session. Les points à confirmer sont dans la question H4.

### 1.3 Dépôt existant [vérifié]

Le dépôt contient un bot Telegram (pyTelegramBotAPI, python-binance, `ta`) déployé sur Railway. On y trouve environ 30 variantes de `main_*.py` et aucun test. Rien n'est réutilisable tel quel pour ATLAS, à part l'expérience métier (RSI/MACD, portefeuilles). Je recommande de **ne pas construire ATLAS dans ce dépôt public** (question H1).

---

## 2. Architecture recommandée

### 2.1 Principes retenus

1. **Minimalisme au départ.** On n'ajoute un composant que lorsqu'une phase en a besoin et que son utilité est démontrée.
2. **Données brutes immuables.** Chaque réponse d'API est archivée telle quelle (horodatage de réception, source, empreinte SHA-256). Les données normalisées sont **dérivées** et peuvent toujours être recalculées à partir des brutes.
3. **Séparation stricte des processus.** Les collecteurs, les agents IA, le moteur de risque et l'exécution tournent dans des conteneurs distincts, chacun avec ses propres droits réseau et ses propres secrets.
4. **Le moteur de risque ne dépend d'aucune IA.** C'est du code Python déterministe, avec une configuration en lecture seule montée depuis l'hôte. Aucun agent n'a de droit d'écriture sur cette configuration.
5. **Fail-closed.** Une donnée périmée, incohérente ou manquante entraîne un refus et une alerte, jamais une valeur inventée.

### 2.2 Architecture de la version minimale (Phases 1 à 3)

```
                  ┌───────────────────────── réseau "collect" (sortie : liste blanche d'hôtes) ─┐
                  │  collector (Python, APScheduler)                                            │
                  │   ├─ kraken / coinbase / bitstamp  (CCXT, méthodes publiques uniquement)    │
                  │   ├─ mempool.space                                                          │
                  │   ├─ coinmetrics community                                                  │
                  │   └─ fred / alfred                                                          │
                  └───────┬─────────────────────────────────────────────────────────────────────┘
                          │ écrit
           ┌──────────────▼──────────────┐      ┌───────────────────────────┐
           │ raw/  (JSONL zstd, immuable)│      │ PostgreSQL 17             │
           │  + manifeste SHA-256        │─────▶│  observations normalisées │
           └──────────────┬──────────────┘      │  contrôles qualité, audit │
                          │ export quotidien    └──────────────┬────────────┘
           ┌──────────────▼──────────────┐                     │ lecture seule
           │ Parquet + DuckDB (recherche)│      ┌──────────────▼────────────┐
           └─────────────────────────────┘      │ API FastAPI (lecture)     │
                                                └──────────────┬────────────┘
                                                ┌──────────────▼────────────┐
                                                │ Dashboard React + LWC     │
                                                └───────────────────────────┘
```

Ce que cette version **ne contient pas** : aucune clé d'exchange, aucune méthode privée de CCXT, aucun moteur d'exécution, aucun conteneur Freqtrade. Un test automatisé vérifiera que le code n'appelle jamais `create_order`, `withdraw`, `fetch_balance` ou une autre méthode privée.

### 2.3 Architecture cible (à partir de la Phase 4)

On ajoute, dans cet ordre et chacun dans son propre conteneur :

- **Agents** (Phase 4). Un orchestrateur Python déterministe appelle les agents. Les agents « calcul » sont du pur Python. Les agents « interprétation » appellent un LLM via le SDK officiel, avec des sorties structurées validées par Pydantic. L'orchestrateur n'a accès qu'à l'API en lecture et à la table `predictions`, en écriture seule.
- **Recherche quantitative** (Phase 5) : VectorBT, TA-Lib, scikit-learn, XGBoost, registre d'expériences.
- **Moteur de risque + portefeuille simulé** (Phase 6) : Freqtrade en `dry_run`, dans un conteneur isolé, sans aucune clé. Il consomme uniquement les signaux approuvés par le moteur de risque.
- **Supervision** (Phase 7) : Prometheus et Grafana.

### 2.4 Organisation du code

La structure du brief (§11) est conservée, avec deux ajustements :

- un **espace de travail uv** (workspace) : un `pyproject.toml` par service. Freqtrade est ainsi isolé dans son propre environnement (GPL, Python ≥ 3.12, 82 dépendances) et ne pollue pas les autres ;
- un dossier `packages/atlas_core/` partagé (schémas Pydantic, horodatage UTC, contrôles qualité, journalisation), pour éviter de dupliquer ces règles dans chaque service.

---

## 3. Bibliothèques retenues et versions compatibles

Les versions sont celles publiées sur PyPI au 10/12/2026 **[vérifié]**. Trois ensembles ont été résolus avec `uv pip compile --python-version 3.13` **[vérifié]** :

| Ensemble | Contenu | Résultat |
|---|---|---|
| MVP (Phases 1 à 3) | 16 dépendances directes | ✅ résolu, 56 paquets |
| Recherche + IA (Phases 4 et 5) | MVP + 10 dépendances | ✅ résolu, 203 paquets |
| Outils qualité | 6 dépendances | ✅ résolu, 42 paquets |
| Freqtrade (isolé) | freqtrade | ✅ résolu, 82 paquets |

`pip-audit` sur les ensembles « Recherche + IA » et « Freqtrade » : **aucune vulnérabilité connue** au 10/12/2026 **[vérifié]**. Les versions ne seront figées qu'au moment de l'implémentation, dans `uv.lock` avec empreintes.

**Python retenu : 3.13.** Il est compatible avec tout l'ensemble, y compris numba et vectorbt, qui exigent < 3.15.

### 3.1 Phases 1 à 3 (MVP)

| Paquet | Version | Licence | Rôle | Justification |
|---|---|---|---|---|
| ccxt | 4.5.97 | MIT | Données exchanges (REST, et WebSocket intégré) | Standard du marché. Couvre Kraken, Coinbase, Bitstamp et Binance avec une interface unique. Le support WebSocket (anciennement « ccxt.pro ») est inclus. |
| httpx | 0.29.0 | BSD-3 | Sources hors exchanges (FRED, Mempool, Coin Metrics…) | Client HTTP asynchrone avec délais d'attente. |
| tenacity | 9.2.1 | Apache-2.0 | Reconnexion, nouvelles tentatives avec attente exponentielle | Évite de réécrire une logique de retry. |
| pydantic / pydantic-settings | 2.14.4 / 2.16.4 | MIT | Schémas, validation, configuration | Exigé par le brief. |
| APScheduler | 3.11.3 | MIT | Planification | Branche 3.x stable. La 4.x n'est pas encore stable. |
| PostgreSQL | 17 (image Docker) | PostgreSQL | Base opérationnelle | |
| SQLAlchemy / psycopg / alembic | 2.1.10 / 3.3.10 / 1.20.1 | MIT / LGPL-3.0 / MIT | Accès BD, migrations versionnées | La licence LGPL de psycopg ne pose pas problème pour un usage en bibliothèque. |
| duckdb | 2.0.1 | MIT | Analyse des historiques | |
| pyarrow | 26.0.1 | Apache-2.0 | Écriture Parquet | |
| pandas | 3.1.2 | BSD-3 | Manipulation des séries | Attention : la version 3.x apporte des changements (copy-on-write, type `string` par défaut). |
| FastAPI / uvicorn | 0.167.0 / 0.56.0 | MIT / BSD-3 | API interne en lecture | |
| structlog | 26.1.0 | MIT/Apache | Journaux JSON structurés | |
| prometheus-client | 0.26.0 | Apache/BSD | Exposition de métriques dès le MVP | Prometheus et Grafana eux-mêmes n'arrivent qu'en Phase 7. |
| React / Vite / TypeScript | 19.3.1 / 8.4.2 / — | MIT | Dashboard | |
| lightweight-charts | 5.4.0 | Apache-2.0 | Graphiques | **Obligation d'attribution TradingView** (mention et lien dans l'interface). |

### 3.2 Phases 4 et 5 (agents, recherche)

| Paquet | Version | Licence | Remarque |
|---|---|---|---|
| anthropic (SDK officiel) | 2.20.0 | Apache-2.0 | Interface LLM principale. Sorties structurées et mise en cache des prompts. |
| openai (SDK officiel) | 3.66.0 | Apache-2.0 | **Optionnel**, seulement si tu veux un second fournisseur (H8). |
| vectorbt | 1.2.2 | **Apache-2.0 + Commons Clause** | Utilisable pour un usage personnel, **interdit à la revente** (voir §5). |
| TA-Lib | 0.8.4 | BSD-2 | **Bonne nouvelle [vérifié]** : des wheels précompilés existent pour macOS arm64 et Linux. Plus besoin d'installer la bibliothèque C avec `brew`. |
| quantstats | 0.0.86 | Apache-2.0 | Encore en version 0.0.x : son API peut changer. À isoler derrière un adaptateur. |
| scikit-learn | 1.10.0 | BSD-3 | `TimeSeriesSplit` et validation purgée. |
| xgboost | 3.4.1 | Apache-2.0 | Seulement après les modèles de référence simples. |
| skfolio | 1.15.10 | BSD-3 | **Différé** : inutile tant qu'il n'y a que deux actifs. |
| mlflow | 3.18.1 | Apache-2.0 | **Optionnel** : c'est un ensemble lourd. Je propose de commencer par un registre d'expériences en tables PostgreSQL et Parquet, et de passer à MLflow si ce registre ne suffit plus. |
| langgraph | 1.3.2 | MIT | **Différé** : l'orchestration commence en Python déterministe. On n'adopte LangGraph que si le graphe devient réellement complexe (boucles, reprises, branchements). |

### 3.3 Phase 6 (simulation)

| Paquet | Version | Licence | Remarque |
|---|---|---|---|
| freqtrade | 2026.11 | **GPL-3.0** | Conteneur dédié, environnement dédié, `dry_run: true`, **sans clé API**. Communication uniquement par sa base et son API REST locale. La licence GPL ne pose pas problème pour un usage privé non distribué. |

### 3.4 Qualité et sécurité

| Outil | Version | Remarque |
|---|---|---|
| pytest / hypothesis | 9.2.0 / 6.170.40 | Hypothesis sert notamment à tester la validation des données (valeurs aberrantes, horodatages limites). |
| ruff / mypy | 0.17.7 / 2.4.1 | mypy en mode `strict` sur `atlas_core` et `risk_engine`. |
| bandit / pip-audit | 1.9.4 / 2.10.1 | Exécutés en intégration continue (CI). |
| Trivy | à fixer | Voir l'alerte §5.2 : épingler une version vérifiée, par empreinte, ou utiliser Grype en second avis. |
| gitleaks | à ajouter | **Ajout proposé** : détecte les secrets avant chaque commit. Il aurait empêché l'incident du §0. |

---

## 4. Bibliothèques écartées ou différées

| Composant | Décision | Raison |
|---|---|---|
| **LiteLLM** | **Écarté** | **Deux compromissions de la chaîne d'approvisionnement sur PyPI en 2026** : versions 1.82.7 et 1.82.8 en mars (groupe TeamPCP, voleur d'identifiants), puis version 1.107.0 le 21 octobre 2026 (wheels piégés, images Docker officielles touchées) **[doc]**. Pour une plateforme qui manipulera des clés API, c'est rédhibitoire. Les SDK officiels Anthropic et OpenAI suffisent. Une interface interne fine (`LLMClient`) garantit l'indépendance vis-à-vis du fournisseur. |
| **Cryptofeed** | Différé | Licence **AGPL-3.0**, Python ≥ 3.13 seulement. Ses fonctions sont couvertes par le WebSocket de CCXT. À reconsidérer seulement pour archiver des carnets d'ordres à haute fréquence. |
| **Valkey** | Différé | Pas nécessaire au MVP : `LISTEN/NOTIFY` de PostgreSQL suffit pour la messagerie interne. À ajouter si un vrai besoin de cache ou de file d'attente apparaît. |
| **skfolio** | Différé | Optimisation de portefeuille inutile avec BTC et ETH seulement. |
| **MLflow** | Optionnel | Voir §3.2. |
| **LangGraph** | Différé | Voir §3.2. |
| **Ollama** | Optionnel | Un modèle local utile demande un GPU ou une machine Apple Silicon avec beaucoup de mémoire. Pertinent seulement pour des tâches légères et confidentielles (classification d'actualités). |
| **`ta`** (utilisé par l'ancien bot) | Remplacé | Plus de publication depuis novembre 2023. TA-Lib le remplace. |
| **python-binance** (ancien bot) | Remplacé | CCXT le remplace. |
| **Dune** | Différé | Depuis 2026, l'offre gratuite **ne donne plus accès à l'API** (accès en lecture seule, essai de 7 jours) **[doc]**. Payant. |

---

## 5. Licences et risques identifiés

### 5.1 Licences

| Licence | Composants | Implication |
|---|---|---|
| MIT / BSD / Apache-2.0 | La majorité | Aucune contrainte pratique. |
| GPL-3.0 | Freqtrade | Libre pour un usage privé. Si tu distribues un jour le logiciel, le code lié devra être publié sous GPL. L'isolation dans un conteneur séparé limite ce couplage. |
| AGPL-3.0 | Cryptofeed (écarté) | L'obligation de publier le code s'étend à un service accessible par le réseau. C'est la raison de son écartement. |
| Apache-2.0 + Commons Clause | VectorBT | **Interdiction de vendre** un produit ou service dont la valeur repose sur VectorBT. Sans effet pour un usage personnel, bloquant pour une commercialisation. |
| LGPL-3.0 | psycopg | Sans effet pour un usage en bibliothèque. |
| CC BY-NC (données) | Coin Metrics Community | **Usage non commercial uniquement** **[doc]**. Coin Metrics aurait été racheté par Talos : les conditions pourraient changer. |
| Attribution | Lightweight Charts | Mention TradingView obligatoire dans l'interface. |

**Conclusion :** la stack proposée convient à un **outil personnel**. Une commercialisation future (vente d'abonnement, signaux payants) exigerait de remplacer VectorBT et les données Coin Metrics, et de revoir l'intégration de Freqtrade.

### 5.2 Risques techniques et de sécurité

| Risque | Gravité | Mesure |
|---|---|---|
| Secrets publiés dans le dépôt actuel (§0) | **Critique** | Révocation immédiate, nouveau dépôt privé, gitleaks en pre-commit et en CI. |
| Attaques de la chaîne d'approvisionnement (LiteLLM ×2 et Trivy en 2026) | Élevée | `uv.lock` avec empreintes, versions épinglées, image Trivy épinglée par empreinte, Dependabot avec revue humaine, **aucune mise à jour automatique**. Aucun secret de valeur dans les conteneurs de recherche. |
| Injection de prompt via les actualités et les réseaux sociaux | Élevée | Le texte externe est passé comme **donnée** dans un bloc délimité, jamais comme instruction. Les agents n'ont aucun outil système. Leurs sorties sont validées par schéma. Ils n'écrivent qu'en ajout dans `predictions`. |
| Biais d'anticipation (look-ahead) dans les données révisées (macro) | Élevée | Utiliser **ALFRED** (dates de disponibilité) pour toute donnée macro utilisée en backtest. Toujours stocker `observed_at` (période mesurée) et `available_at` (date de publication). |
| Écarts de prix entre exchanges, données aberrantes | Moyenne | Au moins trois exchanges de référence, contrôle de l'écart en points de base, marquage sans correction silencieuse. |
| Statut réglementaire de Binance pour un résident suisse | Moyenne | Non confirmé par une source officielle **[doc]**. Proposition : données publiques Binance seulement (funding, open interest), aucun compte. |
| ToS de Farside (flux ETF) | Moyenne | Aucune API ni condition d'utilisation trouvées **[doc]**. Le scraping automatisé est juridiquement incertain (voir H7). |
| Coûts LLM qui dérapent | Moyenne | Plafond mensuel codé en dur côté orchestrateur (refus au-delà), mise en cache des prompts, journal des coûts par appel. |
| Faux sentiment de performance (surapprentissage) | Élevée | Protocole du brief §8, et en plus : registre de **toutes** les expériences, y compris les échecs, avec un compteur de tentatives par hypothèse (correction des tests multiples). |

---

## 6. Sources de données : accessibilité réelle

**Important :** depuis ce conteneur, **aucune source n'a pu être testée** (proxy). La colonne « Accès » repose donc sur la documentation. Les tests réels feront partie de la Phase 2.

| Source | Données | Authentification | Coût | Quotas / limites | Licence / CGU | Recommandation |
|---|---|---|---|---|---|---|
| **Kraken** (REST public) | OHLCV, trades, carnet | Aucune | Gratuit | Compteur de requêtes par IP. L'endpoint OHLC ne renvoie que 720 bougies : l'historique profond passe par les fichiers CSV historiques fournis par Kraken. | CGU Kraken | ✅ **MVP** : référence principale BTC/USD et BTC/CHF. |
| **Coinbase Exchange** (REST/WS public) | OHLCV, trades, carnet | Aucune pour le public | Gratuit | Environ 10 req/s publiques **[doc, à confirmer]** | CGU Coinbase | ✅ **MVP** : deuxième référence, la plus liquide en USD. |
| **Bitstamp** (public) | OHLCV, trades | Aucune | Gratuit | Limites documentées | CGU Bitstamp | ✅ **Ajout proposé** : troisième référence pour le contrôle croisé. |
| **Binance** (public : spot + futures) | Funding, open interest, liquidations, carnet | Aucune pour le public | Gratuit | Système de poids par requête | Accès depuis la Suisse non confirmé officiellement | ⚠️ **Phase 4 (microstructure)**, données publiques seulement, sans compte (H5). |
| **Coin Metrics Community** | Métriques on-chain quotidiennes (adresses actives, offre, MVRV…) | Aucune | Gratuit | **10 requêtes / 6 s par IP**, historique et granularité limités, pas de WebSocket **[doc]** | **CC BY-NC** | ✅ **MVP** : socle on-chain. |
| **mempool.space** | Frais, blocs, mempool, hashrate | Aucune | Gratuit | Limité par IP (non publié précisément). Instance auto-hébergeable. | AGPL (logiciel). Usage raisonnable de l'API publique. | ✅ **MVP**. |
| **Bitcoin Core** (nœud propre) | Blockchain complète, indépendante | RPC local | Matériel | Nœud complet avec `txindex` : **environ 800 Go+ et en hausse [estimation]**. Un nœud élagué ne permet pas l'analyse d'adresses. | MIT | ⏳ **Phase 4 ou plus tard**, selon H6. |
| **FRED / ALFRED** | Taux, inflation, liquidité, dollar | **Clé API gratuite** | Gratuit | Limite par clé | Certaines séries sont soumises au droit d'auteur de tiers (à vérifier série par série) | ✅ **MVP** : DGS10, DGS2, DFF, DTWEXBGS, WALCL, RRPONTSYD, M2SL, T10YIE, DEXSZUS (USD/CHF). Utiliser ALFRED pour les backtests. |
| **SEC EDGAR** (data.sec.gov) | 13F, 8-K, 10-Q (trésoreries BTC des entreprises, détenteurs d'ETF) | Aucune, mais **User-Agent obligatoire avec contact** | Gratuit | **10 req/s maximum**, sinon blocage d'IP **[doc]** | Domaine public | ✅ **Phase 4 (institutionnels)**. Les 13F sont trimestriels avec 45 jours de délai : signal lent. |
| **Flux ETF** (Farside) | Flux quotidiens par ETF | Pas d'API | Gratuit (page web) | — | **Aucune CGU trouvée** **[doc]** | ⚠️ H7 : préférer les **données publiées par les émetteurs** (nombre de parts et avoirs quotidiens d'IBIT, FBTC…), plus fiables juridiquement. |
| **GDELT** | Actualités mondiales, tonalité | Aucune | Gratuit | Limites non strictes | Ouvert | ✅ **Phase 4 (actualités)**. |
| **DefiLlama** | Stablecoins, TVL, liquidité | Aucune pour l'API ouverte | Gratuit (offre Pro payante) | Limites raisonnables | Ouvert | ✅ **Phase 4** : l'offre de stablecoins est un bon indicateur de liquidité crypto. |
| **Dune** | Requêtes SQL on-chain | Clé API | **Payant** (environ 65 USD/mois, non vérifié) | Crédits | CGU Dune | ❌ Différé. |
| **X / Reddit** | Sentiment | Clés API | X : payant. Reddit : CGU restrictives pour l'usage automatisé. | — | Restrictives | ❌ **Agent 07 différé**. Sans source licite et abordable, l'agent sentiment risque de mesurer du bruit. |

**Point de vigilance :** la plupart des indicateurs on-chain « célèbres » (réserves des exchanges, détenteurs long terme, cohortes de baleines) **ne sont pas disponibles gratuitement** avec une qualité suffisante. Les sources gratuites ci-dessus donnent un socle honnête. Les indicateurs avancés exigeront soit un nœud Bitcoin Core avec un travail d'étiquetage des adresses (lourd), soit un fournisseur payant (Glassnode, CryptoQuant, Coin Metrics Pro : plusieurs centaines à plusieurs milliers de CHF par an **[estimation]**).

---

## 7. Budget prévisionnel

Hypothèse de change : 1 USD ≈ 0,80 CHF **[estimation]**. Aucun tarif n'a été vérifié auprès des hébergeurs.

### 7.1 LLM (à partir de la Phase 4) : calcul détaillé

Tarifs Anthropic publiés **[doc]** : Claude Opus 5.5 à 4 USD par million de jetons en entrée et 20 USD par million en sortie ; Claude Sonnet 5.5 à 2 et 10 USD ; Claude Haiku 5.5 à 0,10 et 0,50 USD.

Hypothèse pour un cycle d'analyse complet :

- 6 agents d'interprétation sur Sonnet 5.5, à environ 15 000 jetons en entrée et 2 000 en sortie chacun ;
- synthèse et contradicteur sur Opus 5.5, à environ 30 000 jetons en entrée et 4 000 en sortie chacun ;
- marge de ×1,5 pour le raisonnement.

Résultat : **environ 1 USD par cycle**.

| Fréquence | USD/mois | CHF/mois |
|---|---|---|
| 1 cycle/jour | ~30 | ~25 |
| 4 cycles/jour | ~120 | ~95 |
| 24 cycles/jour | ~720 | ~575 |

La fréquence d'analyse IA domine donc le budget. Je recommande **1 à 2 cycles par jour**, plus des cycles déclenchés par des événements (mouvement de plus de X %), avec un plafond mensuel strict.

### 7.2 Total mensuel

| Poste | Phases 1-3 | Phases 4-8 |
|---|---|---|
| Serveur (8 vCPU, 16-32 Go, 200-500 Go SSD) | 0 (Mac) à 50 | 35 – 80 |
| Disque supplémentaire pour Bitcoin Core (1 To) | — | 0 – 50 (selon H6) |
| API LLM | 0 | 25 – 100 |
| Données payantes | 0 | 0 (au départ) |
| Sauvegardes chiffrées hors site (environ 100-200 Go) | 0 – 5 | 5 – 15 |
| VPN (Tailscale gratuit ou WireGuard) | 0 | 0 |
| **Total** | **0 – 55 CHF** | **65 – 245 CHF** |

L'estimation du brief (130 CHF/mois) se situe dans cette fourchette. Elle est réaliste à condition de limiter la fréquence des cycles IA et de ne pas acheter de données on-chain professionnelles.

### 7.3 Variante économique (recommandée pour démarrer)

Le dimensionnement du brief (8 vCPU, 32 Go) est prévu pour la cible finale. La version minimale n'en a pas besoin : 4 bougies par minute sur 4 marchés représentent environ 2 millions de lignes par an, soit quelques centaines de Mo.

| Poste | Variante économique | CHF/mois |
|---|---|---|
| Serveur | Petit VPS (2 à 4 vCPU, 4 à 8 Go, 80 Go) **[estimation, tarif à vérifier]**. Autre option : un mini-PC d'occasion chez toi, environ 150 à 250 CHF une fois, plus 2 à 4 CHF d'électricité par mois. | 5 – 10 |
| LLM | Agents spécialisés en **Python pur** (gratuit). Quand l'interprétation est nécessaire, Claude Haiku 5.5 (0,10 et 0,50 USD par million de jetons). Synthèse et contradicteur sur Sonnet 5.5, **1 cycle par jour**, via l'API Batch (−50 %) avec mise en cache des prompts. Environ 0,15 à 0,30 USD par cycle. | 0 – 8 |
| Données | Sources publiques uniquement, sans nœud Bitcoin Core. | 0 |
| Sauvegardes | Disque externe et/ou stockage objet chiffré (quelques Go). | 0 – 1 |
| **Total** | | **≈ 5 – 20 CHF** |

**Règle proposée :** aucune dépense LLM tant que les agents en Python pur n'ont pas produit au moins trois mois de prédictions évaluées. Le LLM n'est ajouté que s'il **améliore mesurablement** le score (Brier, calibration) par rapport à ces agents seuls. C'est le même principe que pour les stratégies : on paie pour ce qui a fait ses preuves.

---

## 8. Plan de développement

Durées indicatives, en semaines de travail assisté avec ta relecture.

| Phase | Contenu | Durée | Critère de passage (résumé) |
|---|---|---|---|
| **0** | Cet audit | ✅ | Validation de ce rapport et réponses aux questions du §10 |
| **1** | Nouveau dépôt, workspace uv, Docker Compose (PostgreSQL), schéma BD, migrations, CI (ruff, mypy, pytest, bandit, pip-audit, gitleaks), `SECURITY.md`, `CLAUDE.md` | 1 – 2 | CI verte, `docker compose up` fonctionnel sur ton Mac |
| **2** | Collecteurs BTC : Kraken, Coinbase, Bitstamp, Mempool, Coin Metrics, FRED/ALFRED. Archive brute, normalisation, contrôles qualité, rattrapage d'historique. | 2 – 3 | Voir §9 |
| **3** | API en lecture + dashboard minimal (prix, sources, fraîcheur, qualité des données, macro) | 1 – 2 | Voir §9 |
| **4** | Agents : on-chain, macro, quantitatif, microstructure (Python pur), puis institutionnels, actualités, synthèse et contradicteur (LLM). Journal des prédictions **avant** l'événement. | 3 – 4 | Prédictions horodatées et immuables, scoring automatique à l'échéance |
| **5** | Stratégies de référence, walk-forward, benchmarks (HODL, DCA, cash), registre d'expériences | 3 – 4 | Rapport reproductible à partir d'une empreinte de données et d'un commit |
| **6** | Moteur de risque déterministe, Freqtrade `dry_run`, portefeuille simulé en CHF | 2 – 3 | Tests de refus exhaustifs (données périmées, limites, doublons, redémarrage) |
| **7** | Prometheus/Grafana, alertes, tests de résistance, audit de sécurité, sauvegarde et restauration testées | 2 | Restauration complète réussie depuis une sauvegarde |
| **8** | Simulation prolongée | **≥ 3 mois** | Critères statistiques définis **avant** le début de la simulation |

---

## 9. Critères d'acceptation de la version minimale (Phases 1 à 3)

Tous les critères sont vérifiables par un test ou une mesure.

**Infrastructure**
- [ ] `docker compose up` sur un Mac propre : tous les services sont `healthy` en moins de 10 minutes, en suivant uniquement le guide d'installation.
- [ ] La CI passe : ruff, mypy strict (`atlas_core`), pytest, bandit sans alerte élevée, pip-audit sans vulnérabilité connue, gitleaks sans secret.
- [ ] Aucun secret dans Git. `.env.example` ne contient que des valeurs factices.

**Collecte et intégrité**
- [ ] Collecte continue des bougies 1 minute BTC/USD sur Kraken, Coinbase et Bitstamp, et BTC/CHF sur Kraken.
- [ ] Sur un essai de 72 h, minutes manquantes < 0,5 % par exchange. **Chaque trou est enregistré comme trou**, jamais interpolé.
- [ ] Chaque observation porte : `source`, `instrument`, `observed_at` (UTC), `received_at` (UTC), `unit`, `raw_ref` (empreinte de la réponse brute), `validation_status`.
- [ ] Rejouer la normalisation à partir des fichiers bruts reproduit la table normalisée **à l'identique** (test de régression).
- [ ] Les doublons sont absorbés par une clé unique, et le test d'idempotence passe.
- [ ] Un écart de prix entre exchanges supérieur au seuil configuré est marqué `suspect`, et la donnée est conservée.
- [ ] Les tests Hypothesis sur le module de validation (horodatages futurs, prix ≤ 0, volumes négatifs, sauts extrêmes) passent.
- [ ] Rattrapage historique : BTC/USD quotidien depuis 2015 minimum (fichiers Kraken et/ou pagination Coinbase), avec documentation de la provenance.
- [ ] Mempool (frais, blocs), Coin Metrics (≥ 5 métriques quotidiennes) et FRED (≥ 8 séries, avec dates de publication ALFRED) sont collectés et visibles.

**Affichage**
- [ ] Le dashboard affiche le prix BTC de chaque source, son âge, et un indicateur **rouge** si la dernière donnée dépasse le seuil de fraîcheur.
- [ ] Une page « qualité des données » liste les trous, les rejets et les écarts.
- [ ] Chaque chiffre affiché permet de remonter à sa source et à son heure de réception.
- [ ] Toute donnée de démonstration porte un bandeau **« DONNÉES FICTIVES »**. En mode opérationnel, les fixtures ne peuvent pas être chargées.
- [ ] L'interface est utilisable sur iPhone, iPad et Mac (vérifié par captures d'écran Playwright aux trois tailles).

**Absence de capacité financière**
- [ ] Un test statique échoue si une méthode privée CCXT (`create_order`, `cancel_order`, `fetch_balance`, `withdraw`, `transfer`…) apparaît dans le code.
- [ ] Le collecteur refuse de démarrer si une variable du type `*_API_KEY` ou `*_SECRET` d'exchange est présente dans son environnement.
- [ ] La sortie réseau du conteneur `collector` est limitée à la liste blanche des sources.

**Documentation**
- [ ] `docs/architecture.md`, `docs/data_dictionary.md`, `docs/sources.md` (une fiche par source : URL, CGU, authentification, quotas, coût, fréquence, couverture, limites), guide d'installation macOS, registre des limitations connues.

---

## 10. Questions nécessitant une décision humaine

**H1 — Dépôt.** Je recommande de créer un **nouveau dépôt privé** `atlas-intelligence` plutôt que de réutiliser `zaza-bot-git`, qui est public et a un historique compromis. D'accord ? (Je peux créer le dépôt privé sur ton compte si tu me le demandes.)

**H2 — Purge de l'historique.** Faut-il réécrire l'historique de `zaza-bot-git` pour en retirer `.env` (réécriture de `main` et push forcé) ? Cela ne remplace pas la révocation, mais limite l'exposition future. Autre option : passer ce dépôt en privé ou l'archiver.

**H3 — Ancien bot Telegram.** Le laisser tourner sur Railway (avec un nouveau jeton), l'arrêter, ou l'intégrer plus tard comme canal d'alertes d'ATLAS ?

**H4 — Où développer et collecter ?**
- (a) Autoriser dans cet environnement cloud les hôtes des sources du §6, pour que je puisse tester les collecteurs ici. Docker ne fonctionnera toutefois pas ici.
- (b) Connecter ton Mac à cette session (Remote Control), pour développer et lancer Docker Compose directement chez toi.
- (c) Les deux : code et tests ici, exécution sur ton Mac.

Merci aussi de préciser le modèle de ton Mac (puce, mémoire, espace disque libre) et si Docker Desktop, OrbStack ou Colima est installé.

**H5 — Exchanges.** Valides-tu Kraken, Coinbase et Bitstamp comme références, et Binance pour ses **données publiques seulement** (sans compte) ? Prix de référence en USD, avec conversion en CHF via Kraken BTC/CHF ou le taux FRED DEXSZUS ?

**H6 — Nœud Bitcoin Core.** Le faire tourner (environ 1 To, chez toi ou sur le serveur), ou s'en passer jusqu'à ce que l'agent blockchain en démontre le besoin ?

**H7 — Flux ETF.** Choisir entre : (a) données des émetteurs (recommandé), (b) Farside, sans CGU claire, (c) fournisseur payant.

**H8 — Fournisseurs LLM.** Claude seul (plus simple, une seule clé), ou Claude + OpenAI pour un second avis ? Quel **plafond mensuel strict** en CHF (proposition : 40 CHF) ?

**H9 — Hébergement.** Préférence pour un hébergeur suisse (données en Suisse) ou européen moins cher ? Accès distant uniquement par VPN (Tailscale ou WireGuard) ? Je recommande de n'exposer **rien** directement sur Internet.

**H10 — Usage strictement personnel ?** Si oui, VectorBT et Coin Metrics Community conviennent. Si une commercialisation est envisageable un jour, je dois choisir dès maintenant des alternatives à licence permissive.

**H11 — Langue.** Code et identifiants en anglais, interface et documentation utilisateur en français : d'accord ?

---

## 11. Limites de cet audit

- Aucune source de données n'a pu être interrogée depuis ce conteneur (proxy). Quotas et formats sont tirés de la documentation et seront revérifiés en Phase 2.
- Les CGU complètes de chaque fournisseur n'ont pas été lues ligne par ligne. Ce sera fait, avec citation, dans `docs/sources.md` en Phase 2.
- Les tarifs d'hébergement et des fournisseurs de données sont des estimations non vérifiées.
- Docker n'a pas pu être testé : aucune image n'a été construite ni analysée par Trivy.
- Ton Mac n'a pas été inspecté.
- La résolution des dépendances a été faite pour Linux x86_64 et Python 3.13. La présence de wheels macOS arm64 n'a été vérifiée explicitement que pour TA-Lib.

### Sources consultées

- PyPI JSON API (versions, licences, wheels) : `https://pypi.org/pypi/<paquet>/json`
- Licence VectorBT : https://github.com/polakowo/vectorbt/blob/master/LICENSE.md
- Coin Metrics, limites de requêtes : https://docs.coinmetrics.io/cm-api-spec/rate-limits ; données communautaires : https://docs.coinmetrics.io/packages/coin-metrics-community-data
- SEC, accès à EDGAR : https://www.sec.gov/os/accessing-edgar-data ; https://www.sec.gov/developer
- Dune, offre et facturation : https://docs.dune.com/learning/how-tos/pricing-faqs ; https://docs.dune.com/api-reference/overview/rate-limits
- Farside, tableau des flux ETF BTC : https://farside.co.uk/btc
- Incidents LiteLLM : https://docs.litellm.ai/blog/security-update-march-2026 ; https://www.stepsecurity.io/blog/litellm-1-107-0-compromised-pypi-backdoored-wheels-credential-stealer ; https://bleepingcomputer.com/news/security/litellm-release-pipeline-hacked-to-distribute-info-stealer-malware
- Binance et MiCA (contexte UE) : https://cointelegraph.com/news/binance-eu-service-limits-july-1-mica-effect
- Tarifs Claude : documentation Anthropic (cache du 03/11/2026)
