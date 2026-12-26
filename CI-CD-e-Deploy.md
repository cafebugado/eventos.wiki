# CI/CD e Deploy

## Visão geral dos workflows (`.github/workflows/`)

| Workflow | Dispara em | O que faz |
| --- | --- | --- |
| `ci.yml` | todo PR e push em `main` e `develop` | Auditoria de segurança, lint, testes com cobertura, build |
| `origem-pr.yml` | PR para `main` | Confere se o PR vem da `develop` |
| `release.yml` | push em `main` | Calcula a versão, cria a tag e a GitHub Release com changelog |
| `codeql.yml` | todo PR, push em `main` e `develop`, e toda segunda às 07:00 UTC | Análise estática de segurança (SAST) |
| `pr-labeler.yml` | PRs abertos ou editados | Aplica labels por área do código e confere a descrição do PR |

## `ci.yml` em detalhe

Quatro jobs:

1. **`security`** — instala dependências, roda `pnpm audit --prod` (não bloqueia o pipeline), varre o código por padrões de segredo vazado (chaves AWS, tokens do GitHub, chaves privadas) e valida que todos os security headers obrigatórios (`X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`, `Referrer-Policy`, `Content-Security-Policy`, `Permissions-Policy`) continuam declarados em `next.config.mjs`.
2. **`lint`** — `pnpm format:check` + `pnpm lint`.
3. **`test`** (depende de `lint`) — instala o Chromium do Playwright, roda `pnpm test:coverage`, publica o relatório no Codecov (`fail_ci_if_error: false`).
4. **`build`** (depende de `test` e `security`) — `pnpm build` de produção.

O CI usa Node 22 e pnpm 10.

## `origem-pr.yml`

A `main` só recebe PRs da `develop`. Se o PR vier de outra branch, a verificação falha: mude o destino para `develop`.

## `release.yml` — release automático semver

Dispara a cada merge de `develop` em `main`. A versão oficial é a da tag; o campo `version` do `package.json` não é atualizado. Passos:

1. Ignora commits marcados com `[skip ci]`.
2. Busca a última tag `vX.Y.Z` e analisa todos os commits desde ela.
3. Determina o tipo de bump por **Conventional Commits**: `BREAKING CHANGE`/`!:` → **major**; algum `feat:` → **minor**; caso contrário → **patch**.
4. Cria e publica a nova tag Git.
5. Gera um changelog agrupando commits em Novas Funcionalidades / Correções / Outras Mudanças, e publica uma **GitHub Release**.
6. Publica um resumo da release no `$GITHUB_STEP_SUMMARY`.

## `codeql.yml`

Análise estática de segurança (SAST) para JavaScript/TypeScript, usando as queries `security-extended` + `security-and-quality`. Roda em todo PR, em push para `main` e `develop` e também de forma agendada (toda segunda-feira às 07:00 UTC) para capturar novas regras do CodeQL mesmo sem mudança de código.

## `pr-labeler.yml`

Aplica labels automáticas por área do código alterado (via `.github/labeler.yml` + `actions/labeler`), valida a qualidade/descrição mínima do PR e comenta um checklist quando faltam informações — mantém os PRs organizados sem esforço manual do autor.

## Proteção de branches

| Regra | `develop` | `main` |
| --- | --- | --- |
| Para que serve | Desenvolvimento, branch padrão | Produção |
| Recebe PRs de | Qualquer branch | Só da `develop` |
| Aprovações | 1 | 2 |
| Tipo de merge | Squash | Merge commit |
| Verificações | Lint, Testes, Build, Auditoria de Segurança, Vercel | As mesmas e Origem do PR |

As duas exigem conversas resolvidas e bloqueiam push direto, force push e exclusão. **Não use squash na `main`:** os históricos ficariam diferentes, e os próximos PRs teriam conflitos.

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
