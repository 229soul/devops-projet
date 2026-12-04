# Politique de sécurité

## Versions maintenues

Seule la dernière release publiée sur ce dépôt reçoit des correctifs de sécurité.

## Signaler une faille

Ne décrivez jamais une faille dans une issue publique.
Utilisez l'onglet **Security** → **Report a vulnerability** de ce dépôt.
Nous répondons sous 72 heures.

## Contrôles automatiques

| Contrôle | Outil | Quand | Bloquant |
| :--- | :--- | :--- | :--- |
| Secrets | GitHub Secret Scanning / Push Protection & Gitleaks | À chaque push et à chaque Pull Request | Oui |
| Dépendances | `npm audit --audit-level=high`, `dependency-review-action` & Dependabot | À chaque Pull Request, chaque push sur `main` et en continu | Oui |
| Analyse du code | CodeQL (`javascript-typescript`, suite `security-extended`) | À chaque Pull Request et chaque push sur `main` | Oui |
| Durcissement | Helmet, `express-rate-limit` (100 req/min/IP), limite payload `10kb` et test de fumée HTTP | À chaque requête API et lors du déploiement staging/production | Oui |
| Provenance | SBOM CycloneDX (`npm sbom`) & `actions/attest-build-provenance` | À chaque build sur `main` | Oui (vérifiable avant déploiement) |
