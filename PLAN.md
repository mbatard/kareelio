# Plan — audit npm et vérifier Nginx

## Objectif

Auditer les dépendances npm du dépôt, appliquer les mises à jour nécessaires sans changement majeur forcé, et vérifier les références Nginx dans les Dockerfile.

## Tâches

- [x] Exécuter `npm audit` sur les manifestes npm suivis et examiner les vulnérabilités.
- [x] Appliquer les mises à jour npm compatibles et mettre à jour les lockfiles.
- [x] Vérifier les Dockerfile : si une image Nginx y est utilisée, la passer à la dernière version disponible.
- [x] Relancer les audits et validations pertinentes; examiner README, CHANGELOG et AGENTS pour des mises à jour requises.

## Risques / suivi

- L’audit racine signale encore 36 vulnérabilités modérées dans le `npm` embarqué par `@semantic-release/npm` (dont `glob` et `minimatch`). L’audit production (`npm audit --omit=dev`) est propre. `npm audit fix` ne sait pas remplacer ces dépendances embarquées; `--force` propose de rétrograder `semantic-release` 25 vers 21.1.2, donc n’a pas été appliqué.
- Aucun Dockerfile ne référence une image Nginx; aucune modification Docker n’est nécessaire.
- Aucun changement README/CHANGELOG/AGENTS n’est requis pour ces mises à jour internes de dépendances.

## Plan — rebuild manuel des images Docker

### Objectif

Ajouter au workflow Docker un déclenchement manuel avec une case à cocher qui force la récupération des images de base et un build sans cache, tout en réutilisant le cache pour les exécutions normales.

### Tâches

- [x] Ajouter l’option booléenne au `workflow_dispatch` du workflow Docker.
- [x] Rendre le cache BuildKit conditionnel pour les builds Backend et Frontend, y compris les builds PR et les publications.
- [x] Valider le workflow et examiner les impacts README, CHANGELOG et AGENTS.

### Risques / suivi

- Le déclenchement manuel existant publie déjà des images; cette modification ne change ni les permissions ni la politique de publication.
- Le workflow `release.yml` reste inchangé : son déclenchement manuel passe par semantic-release et ne rebâtit les images que si une release est effectivement créée.
- Validation : `actionlint`, `git diff --check`, `make lint` et `make test` passent. README et CHANGELOG documentent maintenant le mode cache et l’option manuelle; AGENTS n’a pas besoin d’être modifié. Pour revenir au comportement précédent, rétablir les options `pull: true` et `no-cache: true` et retirer les exports de cache.
