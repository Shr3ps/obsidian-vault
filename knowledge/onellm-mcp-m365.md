---
type: knowledge
source: claude-code
created: 2026-11-23
updated: 2026-11-23
tags: [onellm, mcp, m365, sharepoint, claude-code]
---

# MCP Microsoft 365 via OneLLM

Microsoft 365 (mail, Teams, fichiers SharePoint/OneDrive) est accessible en MCP sous sa propre identité via OneLLM depuis le 2026-11-16.

- Doc de configuration : https://claranet-fr.atlassian.net/wiki/spaces/AICLARA/pages/4430037158 (section « Serveurs à OAuth par utilisateur »)
- Catalogue des tools : https://claranet-fr.atlassian.net/wiki/spaces/AICLARA/pages/4430725325
- Serveurs : `m365_mail`, `m365_teams`, `m365_files`, `slack_as_me` ; URL `https://onellm.ai.fr.clara.net/mcp/<serveur>`, pas besoin de `x-mcp-servers`.
- Clef OneLLM nominative (`clara onellm key`) dans l'en-tête `x-litellm-api-key`, jamais dans `Authorization` (réservé au jeton OAuth). Les clefs de projet n'y ont pas accès (groupe `mcp_claranet_oauth`).
- Consentement Microsoft une fois par serveur, au premier usage (`/mcp` dans Claude Code pour relancer l'auth).

## Poste de jre
- 2026-11-23 : `m365_files` ajouté en scope user dans Claude Code, en-tête `Bearer ${ONELLM_TOKEN}` (variable à exporter dans le shell qui lance Claude Code). Consentement donné et connecté le 2026-11-23 (`/mcp` : « Signed in and connected »), lecture du site SharePoint FR-SminaireCLTFY27 vérifiée.
- 2026-11-23 : `slack_as_me` ajouté de la même façon (scope user), pour lire les canaux privés (le MCP Slack OneLLM standard ne voit que les canaux publics).
