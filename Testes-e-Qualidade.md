# Testes e Qualidade

## Testes unitários e de componente (Vitest)

- **Runner:** Vitest v4, configurado em `vitest.config.js` com dois "projects":
  - `unit` — ambiente `jsdom`, `globals: true`, setup em `src/test/setup.js`, roda todo arquivo `**/*.{test,spec}.{js,jsx}` (exceto `e2e/` e `stories/`).
  - `storybook` — roda as stories do Storybook como testes de interação/acessibilidade, em navegador real via `@vitest/browser-playwright` (Chromium headless).
- **Biblioteca de testes:** Testing Library (`@testing-library/react`, `/dom`, `/user-event`, `/jest-dom`) — testes orientados a comportamento do usuário, não a detalhes de implementação.
- **Mock de API:** MSW (Mock Service Worker) v2, com handlers em `src/test/mocks/handlers.js` e servidor em `src/test/mocks/server.js`. Cada serviço (`eventService.js`, `galleryService.js`) tem seu `*.test.js` cobrindo sucesso, mapeamento de dados e propagação de erro com `status`.
- Praticamente todo componente, hook, util e page tem um arquivo `*.test.jsx`/`*.test.js` ao lado (padrão consistente em todo `src/`).

### Comandos

```bash
pnpm test           # modo watch
pnpm test:run       # roda uma vez
pnpm test:ui        # interface visual do Vitest
pnpm test:coverage  # com relatório de cobertura
```

### Cobertura mínima obrigatória

Definida em `vitest.config.js` (`coverage.thresholds`), provider **v8**:

| Métrica | Mínimo |
| --- | --- |
| Linhas | 55% |
| Funções | 50% |
| Branches | 48% |
| Statements | 55% |

O CI falha se a cobertura cair abaixo desses números (histórico no `CHANGELOG.md` mostra que já foram ajustados antes — `fix(ci): thresholds de cobertura ajustados`).

## Testes end-to-end (Playwright)

Configurados em `playwright.config.js`:

- `testDir: './e2e'`, projeto único `chromium` (Desktop Chrome).
- `baseURL: http://localhost:3000` — sobe o próprio `pnpm dev` como `webServer` automaticamente (com `reuseExistingServer` fora do CI).
- No CI: `retries: 2`, `workers: 1`, reporter `github`, `trace: 'on-first-retry'`, `screenshot: 'only-on-failure'`.

Specs existentes em `e2e/`:

- `app.spec.js` — fluxos gerais da aplicação.
- `favoritos.spec.js` — favoritar/desfavoritar eventos.
- `mobile-nav.spec.js` — navegação mobile.
- `pwa.spec.js` — comportamento de PWA.

### Comandos

```bash
pnpm test:e2e        # roda os testes E2E
pnpm test:e2e:ui     # interface visual do Playwright
npx playwright install  # instalar os browsers na primeira vez
```

## Storybook

- Versão 10, configurado em `.storybook/main.js` e `.storybook/preview.jsx`, com integração `@storybook/nextjs-vite`.
- Addons: `addon-a11y` (acessibilidade), `addon-docs`, `addon-vitest` (roda stories como testes), `addon-mcp`, além de `@chromatic-com/storybook`.
- Componentes com arquivo `.stories.jsx`: `BackButton`, `ComingSoonButton`, `EventCard`, `EventRecommendations`, `FavouriteEventButton`, `Footer`, `Header`, `Modal`, `Pagination`, `RichText`, `ShareButtons`, `ThemeToggleSwitch`, `ViewToggle`, entre outros.

### Comandos

```bash
pnpm storybook          # modo dev (porta 6006)
pnpm build-storybook    # build estático
```

## Linting e formatação

- **ESLint 9** (`eslint.config.mjs`), baseado em `eslint-config-next`, com `eslint-plugin-prettier` e `eslint-plugin-storybook`. Regras de destaque (documentadas em `docs/CONTRIBUTING.md`): proibido `console.log` (usar `console.warn`/`console.error`), sempre `===`, preferir `const`, arrow functions em callbacks, sem variáveis não usadas (exceto prefixadas com `_`).
- **Prettier 3** (`.prettierrc`): sem ponto e vírgula, aspas simples, 2 espaços de indentação, trailing comma, máximo 100 caracteres por linha.

```bash
pnpm lint            # verifica
pnpm lint:fix         # corrige automaticamente
pnpm format           # formata tudo
pnpm format:check     # verifica formatação sem alterar
```

## Git hooks (Husky + lint-staged + commitlint)

Instalados automaticamente pelo script `prepare` do `pnpm install`.

- **`pre-commit`**: roda `lint-staged` (ESLint + Prettier) apenas nos arquivos modificados/staged (configurado em `.lintstagedrc.js`).
- **`commit-msg`**: roda `commitlint` (`commitlint.config.js`, baseado em `@commitlint/config-conventional`) — bloqueia commits fora do padrão Conventional Commits (ver [[Fluxo de Trabalho]]).

## Segurança automatizada

- **CodeQL** (`.github/workflows/codeql.yml`) — análise estática (SAST) em todo PR e em push para `main` e `develop`, mais uma execução agendada semanal (segundas, 07:00 UTC) para pegar novas regras. Roda com queries `security-extended` + `security-and-quality`.
- **`pnpm audit --prod`** no job de segurança do CI (`continue-on-error: true` — não bloqueia o pipeline, mas fica visível no log).
- Um passo do CI faz `grep` no código por padrões de segredo vazado (`sk_live`, `AKIA...`, chaves privadas PEM, tokens `ghp_`/`gho_`) e falha o build se encontrar.
- Um passo do CI valida que os security headers obrigatórios continuam presentes em `next.config.mjs`.
- **Dependabot** mantém dependências (npm e GitHub Actions) atualizadas automaticamente — visível nas branches `dependabot/*` do repositório.

Veja também: [[CI CD e Deploy]], [[Fluxo de Trabalho]], [[Troubleshooting]].
