# AGENTS.md — Conventions du projet Kareelio

## Git Workflow

- **Jamais de push direct sur `main`** — toujours via feature branch + PR
- Branch naming : `feat/...`, `fix/...`, `chore/...`
- Squash merge sur main (historique propre)
- Supprimer la branch après merge

## Commit Convention (Conventional Commits)

- Format : `<type>(<scope>): <description>`
- Types : `feat`, `fix`, `chore`, `refactor`, `test`, `docs`, `ci`
- Scope : `auth`, `admin`, `profile`, `jobs`, `k8s`, `docker`, `migration`, `i18n`
- Pas de `.` à la fin du titre
- Exemples :
  - `feat(auth): add email verification`
  - `fix(migration): make 007 idempotent`
  - `chore(deps): bump vite to v7`

## Build & Test

- `make dev` — lance Docker Compose (Postgres + backend + frontend)
- `make test` — go test + vitest
- `make lint` — go vet + eslint
- `make build` — go build + vite build
- `make deploy VERSION=x.y.z` — déploie sur K8s
- **Avant de créer une PR** : `make lint && make test` doit passer

## Documentation

- Pour chaque plan/PR, vérifier si `README.md`, `CHANGELOG.md` et `AGENTS.md` doivent être mis à jour
- `README.md` doit refléter les fonctionnalités, routes API, variables d'environnement et procédures de déploiement visibles pour les opérateurs/développeurs
- `CHANGELOG.md` doit être tenu à jour pour les changements utilisateurs/opérateurs entre releases, même si semantic-release génère aussi les GitHub Releases
- `AGENTS.md` doit être mis à jour quand le workflow, les commandes, les règles de sécurité ou les conventions changent
- Les changements de documentation doivent rester dans la même PR que le code associé, sauf PR docs dédiée explicite

## OpenCode Workflow

- Configuration projet uniquement : `opencode.json` + `.opencode/`
- Agents principaux :
  - `platform-plan` — GPT-5.5, lecture seule, planification Platform/SRE
  - `platform-build` — GPT-5.4 mini, agent par défaut, implémentation incrémentale
  - `platform-review` — GPT-5.5, lecture seule, review sécurité/fiabilité
  - `platform-commit` — GPT-5.4 mini, workflow git/PR sécurisé
- Slash commands :
  - `/plan <objectif>` — crée/met à jour `PLAN.md`
  - `/next` — implémente uniquement la prochaine tâche non cochée de `PLAN.md`
  - `/review` — review du diff courant vs `PLAN.md`
  - `/commit` — commit sécurisé en Conventional Commit
  - `/pr` — push feature branch + création PR
- Pour toute tâche non triviale : commencer par `/plan`, puis avancer avec `/next`
- `PLAN.md` est la source de vérité du travail incrémental en cours
- Après chaque étape : valider, cocher la tâche, ajouter les risques/follow-ups découverts
- Pour Go/TypeScript : validation ciblée puis build/lint/test pertinents
- Pour Docker/K8s/Helm/Terraform : inclure impact, validation dry-run/plan, et rollback
- Pour GitHub Actions : ne jamais utiliser `pull_request_target` sans revue sécurité explicite
- Ne jamais exposer `secrets.*` dans un workflow `pull_request`
- Les agents de review/plan ne doivent pas modifier les fichiers

## Sécurité (règles critiques)

- Passwords : 12+ caractères, majuscule, minuscule, chiffre, spécial
- Cookies : Secure, HttpOnly, SameSite
- Secrets : jamais en dur, toujours via env vars ou K8s secrets
- CSRF : fail-closed sur POST/PUT/PATCH/DELETE sans Origin/Referer
- Dependabot : reviewer et merger les PRs régulièrement
- GitHub Actions : permissions minimales, pas de secrets sur PR externe, publication uniquement sur événements de confiance (`push` main/tags)
- Terraform : jamais de `terraform destroy` sans approbation explicite
- Kubernetes : jamais de suppression destructive (`kubectl delete`) sans approbation explicite

## Releases

- semantic-release sur merge to main → crée le tag + GitHub Release + Docker tags
- Ne pas utiliser de plugin semantic-release qui commit/push sur `main` (`@semantic-release/git`, `@semantic-release/changelog`) tant que `main` est protégé
- Tags : `v1.2.3`
- Images Docker : `ghcr.io/mbatard/kareelio-backend`, `ghcr.io/mbatard/kareelio-frontend`

## Déploiement

### Local
```bash
make dev          # Docker Compose up --build
make stop         # Docker Compose down
make dev-d        # Detached mode
make logs         # Follow logs
```

### Production (K8s)
```bash
# 1. Créer et merger la PR sur main
# 2. semantic-release crée le tag, la GitHub Release et push les images Docker
# 3. Déployer :
make deploy VERSION=x.y.z

# 4. Vérifier :
make deploy-status
make deploy-logs
```

## Structure du Projet

```
backend/          Go 1.27.5, chi router, pgx, bcrypt
  cmd/server/     Point d'entrée
  internal/       Handlers, middleware, models, repository, validation, config, mailer
  migrations/     SQL migrations (001-xxx.up.sql / .down.sql)
frontend/         React 18, TypeScript, Vite, Tailwind, i18next
  src/pages/      Pages React
  src/components/ Composants réutilisables
  src/i18n/       Traductions fr.json, en.json
  src/services/   API client (axios)
deploy/k8s/       Manifests Kubernetes
marketing/        Screenshots Playwright + seed SQL
```

## Environments

| Env | URL | Stack |
|---|---|---|
| Local | localhost:5173 | Docker Compose |
| Production | app.kareelio.fr | K8s (Traefik, CiliumNetworkPolicy) |
