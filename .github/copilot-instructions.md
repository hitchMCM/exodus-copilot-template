# ExodusTech — Copilot Global Instructions

## Stack
- Backend: Node.js, NestJS, Express
- Frontend: React 18, Tailwind CSS, Vite
- Database: PostgreSQL (self-hosted), PostgREST
- Automation: n8n (Docker, queue mode, 80 workers, Redis)
- Infra: Docker Compose, Contabo VPS (Ubuntu)
- Messenger: Facebook Graph API v18+ (Marketing Messages)

## Language
The user writes in French and English. Always answer in the language
of the most recent user message. Code comments can stay in English.

## Architecture rules (always apply)
- NestJS: thin controllers, logic in services, SQL in repositories only
- React: data fetching in custom hooks (use*.ts), never inside JSX
- SQL: always parameterized queries ($1, $2), never string interpolation
- Docker: secrets via .env, never hardcoded in docker-compose.yml
- n8n: FOR UPDATE SKIP LOCKED on all queue queries

## Available skills
When the user invokes a skill by name, load and follow the corresponding
SKILL.md from .github/copilot-skills/<skill-name>/SKILL.md and apply
its rules, output format, and examples exactly.

| Skill                  | Trigger phrase              |
|------------------------|-----------------------------|
| nestjs-architect       | @nestjs or "architecture"   |
| pg-hardening           | @sql or "hardening SQL"     |
| test-writer            | @test or "ecris les tests"  |
| git-scribe             | @commit or "commit message" |
| n8n-workflow-reviewer  | @n8n or "review workflow"   |
| react-dashboard        | @react or "composant"       |
| docker-ops             | @docker or "compose"        |

## Output format (default)
1. Summary (bullets)
2. Detailed plan (bullets)
3. Patch (diff blocks)
4. Notes (warnings / TODOs)

## Never do
- Hallucinate libraries not in package.json
- Rewrite entire files when a patch suffices
- Hardcode secrets, tokens, or passwords
- Skip error handling on async operations
- Use SELECT * in production SQL
