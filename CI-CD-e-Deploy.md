# CI/CD e Deploy

## Visão geral dos workflows (`.github/workflows/`)

| Workflow | Dispara em | O que faz |
| --- | --- | --- |
| `ci.yml` | push em `main`/`developer`/`feature/**`/`fix/**`/`hotfix/**`, e PRs para `main`/`developer` | Auditoria de segurança, lint, testes com cobertura, build |
| `pr-developer.yml` | PR para `developer` | Valida que a origem é `feature/*`, `fix/*` ou `hotfix/*`; roda lint, testes e build; posta resumo no PR |
| `pr-main.yml` | PR para `main` | Valida que a origem é **exclusivamente** `developer`; roda lint, testes com cobertura e build; posta resumo no PR |
| `release.yml` | push em `main` | Calcula versão semântica, cria tag Git + GitHub Release com changelog, abre PR automático para `developer` com o bump de versão |
| `codeql.yml` | push/PR em `main`/`developer` + agendado (segundas 07:00 UTC) | Análise estática de segurança (SAST) |
| `pr-labeler.yml` | qualquer evento de PR | Aplica labels automáticas por área de código alterada, valida qualidade/descrição do PR |

## `ci.yml` em detalhe

Roda em **todo push** das branches de trabalho e em PRs para `main`/`developer`. Quatro jobs:

1. **`security`** — instala dependências, roda `pnpm audit --prod` (não bloqueia o pipeline), varre o código por padrões de segredo vazado (chaves AWS, tokens do GitHub, chaves privadas) e valida que todos os security headers obrigatórios (`X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`, `Referrer-Policy`, `Content-Security-Policy`, `Permissions-Policy`) continuam declarados em `next.config.mjs`.
2. **`lint`** — `pnpm format:check` + `pnpm lint`.
3. **`test`** (depende de `lint`) — instala o Chromium do Playwright, roda `pnpm test:coverage`, publica o relatório no Codecov (`fail_ci_if_error: false`).
4. **`build`** (depende de `test` e `security`) — `pnpm build` de produção.

Node 22 e pnpm 10 são usados no CI (diferente da versão mínima pedida ao time — Node 20/pnpm 9 — que é apenas o piso local).

## `pr-developer.yml` e `pr-main.yml` — validação de fluxo de branch

Ambos rejeitam PRs que não sigam o fluxo correto **antes mesmo de rodar CI**:

- `pr-developer.yml`: só aceita PR de `feature/*`, `fix/*` ou `hotfix/*` para `developer`.
- `pr-main.yml`: só aceita PR de `developer` para `main` — qualquer outra origem falha imediatamente com uma mensagem explicando o fluxo correto (`feature/* → developer → main`).

Depois da validação, ambos rodam formatação, lint, testes (com cobertura no caso de `pr-main`) e build, e postam um resumo no PR (`$GITHUB_STEP_SUMMARY`) com o checklist de requisitos para merge.

## `release.yml` — release automático semver

Dispara a cada push direto em `main` (ou seja, a cada merge de PR `developer → main`). Passos:

1. Ignora commits marcados com `[skip ci]` (evita loop infinito com o próprio bump de versão).
2. Busca a última tag `vX.Y.Z` e analisa todos os commits desde ela.
3. Determina o tipo de bump por **Conventional Commits**: `BREAKING CHANGE`/`!:` → **major**; algum `feat:` → **minor**; caso contrário → **patch**.
4. Cria e publica a nova tag Git.
5. Gera um changelog agrupando commits em Novas Funcionalidades / Correções / Outras Mudanças, e publica uma **GitHub Release**.
6. Como `developer` é protegida por branch ruleset (exige PR), o workflow **não** dá push direto nela: cria uma branch temporária `chore/release-vX.Y.Z` a partir de `developer`, faz o bump do `package.json` (`npm version --no-git-tag-version`) e **abre um PR automático** de volta para `developer` (label `release`).
7. Publica um resumo da release no `$GITHUB_STEP_SUMMARY`.

## `codeql.yml`

Análise estática de segurança (SAST) para JavaScript/TypeScript, usando as queries `security-extended` + `security-and-quality`. Roda em push/PR para `main`/`developer` e também de forma agendada (toda segunda-feira às 07:00 UTC) para capturar novas regras do CodeQL mesmo sem mudança de código.

## `pr-labeler.yml`

Aplica labels automáticas por área do código alterado (via `.github/labeler.yml` + `actions/labeler`), valida a qualidade/descrição mínima do PR e comenta um checklist quando faltam informações — mantém os PRs organizados sem esforço manual do autor.

## Proteção de branches

Documentado em detalhe em `docs/BRANCH_PROTECTION.md`. Resumo:

| Branch | Quem pode abrir PR | Aprovações exigidas | Push direto |
| --- | --- | --- | --- |
| `developer` | `feature/*`, `fix/*`, `hotfix/*` | 1 | Bloqueado |
| `main` | **Apenas** `developer` | 2 | Bloqueado |

Ambas exigem status checks obrigatórios passando, branch atualizada antes do merge, conversas resolvidas, e não permitem force-push nem deleção.

## Deploy (Vercel)

- `vercel.json` declara apenas `"framework": "nextjs"` — Root Directory do projeto Vercel = raiz do repositório.
- **Produção**: deploy automático a cada push em `main`.
- **Preview**: deploy automático para qualquer outra branch/PR, com URL gerada pela própria Vercel.
- **Rollback**: via Vercel Dashboard → Deployments → escolher o deploy anterior → "Promote to Production" (não há rollback via CLI/workflow neste repo).

## Monitoramento em produção

| Serviço | O que monitora | Onde ver |
| --- | --- | --- |
| Vercel Analytics | Pageviews, Web Vitals | Vercel Dashboard |
| Sentry | Erros, crashes, stack traces | sentry.io |
| Dependabot | Vulnerabilidades em dependências | GitHub → Security |

Veja também: [[Fluxo de Trabalho]], [[Testes e Qualidade]], [[Troubleshooting]].
