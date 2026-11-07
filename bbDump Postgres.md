---
tags:
  - postgresql
---
1. bbDump est un gestionnaire PostgreSQL moderne en Electron + Vue + TypeScript créé par un dev indé français, qui remplace les tâches CLI (pg_dump, pg_restore, navigation de tables) par une interface propre et fluide.
2. L'outil expose 31 outils MCP aux agents IA, permettant à Claude ou d'autres LLM d'interroger la DB, consulter le schéma et tester des requêtes avec un système de confirmation pour les mutations.
3. Les backups sont chiffrés en AES-256-GCM, le projet est jeune (sorti fin mars), disponible sur macOS et Linux en beta, sans support Windows pour l'instant, et sous licence MIT sur GitHub.