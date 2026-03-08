# ExodusTech — Copilot Skills Template

Template GitHub avec 7 skills Copilot + Claude préconfigurés pour le stack
ExodusTech : Node.js, NestJS, React, PostgreSQL, n8n, Docker.

## Skills disponibles

| Skill | Commande | Usage |
|-------|----------|-------|
| nestjs-architect | `/nestjs-architect` | Architecture NestJS, modules, DI |
| pg-hardening | `/pg-hardening` | Sécurité SQL, RLS, indexes |
| test-writer | `/test-writer` | Tests Jest + Supertest |
| git-scribe | `/git-scribe` | Commit messages + PR descriptions |
| n8n-workflow-reviewer | `/n8n-workflow-reviewer` | Review workflows n8n |
| react-dashboard | `/react-dashboard` | Composants React + hooks |
| docker-ops | `/docker-ops` | Docker Compose + VPS |

## Utilisation dans Copilot Chat

Dans VS Code, ouvre Copilot Chat (Ctrl+Alt+I), tape `/` puis le nom du skill.

## Créer un nouveau projet depuis ce template
```bash
gh repo create mon-projet --template TON-USERNAME/exodus-copilot-template --clone --private
```
