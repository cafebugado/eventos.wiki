# Setup Local

Guia para montar o ambiente de desenvolvimento pela primeira vez. Versão resumida de `docs/SETUP_INICIAL.md`.

## Pré-requisitos

| Ferramenta | Versão mínima |
| --- | --- |
| Node.js | 22.x (a mesma do CI) |
| pnpm | 10.x |
| Git | 2.x |

```bash
node --version
pnpm --version
git --version
```

Se não tiver o pnpm instalado:

```bash
npm install -g pnpm
# ou
corepack enable
corepack prepare pnpm@latest --activate
```

## Passo a passo

### 1. Clonar o repositório

```bash
git clone https://github.com/Comunidade-Cafe-Bugado/eventos.git
cd eventos
```

### 2. Instalar dependências

```bash
pnpm install
```

Esse comando instala as dependências **e** configura os git hooks (Husky) automaticamente via script `prepare`. Nunca delete o `pnpm-lock.yaml` — ele garante versões consistentes entre a equipe.

### 3. Configurar variáveis de ambiente

```bash
cp .env.example .env.local
```

Não é obrigatório preencher nada — todas as variáveis (`NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_SENTRY_DSN`) têm defaults de produção sensatos. Sem configuração, o app local já consome a API pública de produção normalmente. Só declare `NEXT_PUBLIC_API_BASE_URL` se quiser apontar para um backend local/staging (ver [[API e Integrações]]).

**Nunca commite `.env.local`** — já está no `.gitignore`.

### 4. Confirmar os git hooks

```bash
pnpm exec husky
```

Garante que `pre-commit` (lint-staged) e `commit-msg` (commitlint) estão ativos.

### 5. Rodar o projeto

```bash
pnpm dev
```

Acesse **http://localhost:3000** — você deve ver a Home com a listagem de eventos reais vindos da API de produção.

### 6. Verificar se está tudo certo

```bash
pnpm test:run       # testes unitários
pnpm test:coverage  # com cobertura
pnpm lint            # linting
pnpm format:check    # formatação
```

Se tudo passar sem erro, o ambiente está pronto.

### 7. Configurar o editor (VS Code recomendado)

Extensões recomendadas:

| Extensão | ID |
| --- | --- |
| ESLint | `dbaeumer.vscode-eslint` |
| Prettier | `esbenp.prettier-vscode` |
| EditorConfig | `editorconfig.editorconfig` |

`settings.json` sugerido:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}
```

## Todos os scripts disponíveis

| Comando | O que faz |
| --- | --- |
| `pnpm dev` | Servidor de desenvolvimento |
| `pnpm build` | Build de produção |
| `pnpm start` | Roda o build de produção localmente |
| `pnpm lint` / `pnpm lint:fix` | ESLint |
| `pnpm format` / `pnpm format:check` | Prettier |
| `pnpm test` / `pnpm test:run` | Vitest (watch / execução única) |
| `pnpm test:ui` | Interface visual do Vitest |
| `pnpm test:coverage` | Vitest com relatório de cobertura |
| `pnpm test:e2e` / `pnpm test:e2e:ui` | Playwright (E2E) |
| `pnpm storybook` / `pnpm build-storybook` | Storybook |

## Próximo passo

Ambiente pronto — leia [[Fluxo de Trabalho]] para aprender o processo do dia a dia (branches, commits, PRs), ou [[Troubleshooting]] se algo não funcionar de primeira.
