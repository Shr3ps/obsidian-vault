---
type: knowledge
source: claude-code
created: 2026-11-19
updated: 2026-11-19
tags: [cityz, gitlab-ci, onevault, terraform]
---

# Cityz - CI Terraform (template guilde) et OneVault

## Faits

- Dépôt GitLab `CMP-5Q9KQR/projects/PRJ-ZF6J92/terraform` (id 19384). MR !126, branche `chore/pipeline-guilde-tf-v0.53.2` : refonte de la CI sur le template guilde `terraform-gitlab-ci-templates` v2.5.2 (202 stacks en matrix ; stacks dans `.gitlab/ci/stacks.yml`, jobs de sauvegarde Azure dans `.gitlab/ci/backups.yml`).
- Runners partagés désactivés ; seul runner : `cla-ctm-az-runner-prd`. Variables de tag surchargées dans `.gitlab-ci.yml` : `SHARED_RUNNER_TAG`, `VAULT_RUNNER_TAG`, `TEST_TOOL_VERSIONS_RUNNER_TAG`, `SECRETS_RUNNER_TAG`, `TRIVY_RUNNER_TAG`.
- Blocage : le job `vault` des pipelines enfants échoue (`Failed to connect to vault.fr.clara.net port 443`) car les IP de sortie du runner ne sont pas whitelistées sur OneVault. Ticket de whitelist : ISS-100070407 (créé avant le 2026-11-19).
- Le runner sort sur internet via l'Azure Firewall `afw-hub-prd-frc` (rg `rg-platform-con-network`, souscription connectivity `deabfb68-a122-4a56-b4c6-d85dd118d2b1`), 2 IP publiques à whitelister toutes les deux (SNAT aléatoire) : `20.19.242.85`, `20.19.246.48`.
- Le template v2.5.2 n'a pas de flag pour se passer de OneVault (job vault, job secrets, `.vault_auth_fallback`, auth Azure par `vault kv get`, chiffrement du plan par Vault transit). 28 stacks lisent aussi des secrets OneVault au plan. Décision : whitelist des IP plutôt qu'une CI sans Vault.
- 2026-11-19, après la whitelist : 403 `permission denied` au login JWT (`auth/gitfr_jwt/login`, rôle `synced-customers-prj-zf6j92`). Le rôle a `token_bound_cidrs = [127.0.0.1]` et seulement les policies `synced-customers-prj-zf6j92` (customers_shared_secret) et `onegit-default-customer-policy`. Il manque les lectures/écritures sur `internal_shared_secret/data/CMP-5Q9KQR/PRJ-ZF6J92/...` (SP claranet-deploy et claranet-tools, terraform, ops4ops, gitlab, docker-hub, accounts/system, gitlab-ci) et `secret/data/cloud/engagementtransformation/global/slack/signalfx`.
- Sécurité : la variable de groupe `ARM_SECRET_ID` (SP avec droits prod, héritée de l'ancienne CI) n'est ni masquée ni protégée.

## Comment c'est vérifié

- Logs du pipeline enfant 9143919 (2026-11-13) ; requête Azure Resource Graph sur les firewalls et NAT gateways (2026-11-13) ; lecture du template v2.5.2 et des helpers v5.1.3.

## Liens

- [[onevault]]
