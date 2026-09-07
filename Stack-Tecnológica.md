# Stack Tecnológica

Levantamento completo das tecnologias usadas no projeto, extraído diretamente do `package.json` e da configuração do repositório.

## Framework e runtime

| Tecnologia | Versão | Uso |
| --- | --- | --- |
| **Next.js** | 16.3.1 | Framework principal — App Router, Server Components, geração de metadata/sitemap/robots/manifest nativos |
| **React** | 19.2.4 | Biblioteca de UI |
| **React DOM** | 19.2.4 | Renderização |
| **Node.js** | 20.x (mín. exigido pela equipe) / CI roda em 22 | Runtime |
| **pnpm** | 9.x (equipe) / CI usa 10 | Gerenciador de pacotes (workspace único, ver `pnpm-workspace.yaml`) |

## UI e design system

| Tecnologia | Uso |
| --- | --- |
| **MUI (Material UI) v9** (`@mui/material`, `@mui/icons-material`) | Biblioteca de componentes de UI |
| **@mui/material-nextjs** | Integração oficial do MUI com o App Router (registry de estilos SSR) |
| **Emotion** (`@emotion/react`, `@emotion/styled`) | Motor CSS-in-JS por baixo do MUI |
| **next/font/google (DM Sans)** | Fonte principal, self-hosted no build (sem requisição externa em runtime) |
| Tokens de design próprios (`src/theme/tokens/`) | Escala de cor "vivo-violeta" portada do design system Café Bugado |

O projeto favorece a prop `sx` do MUI em vez de `styled()` para estilização pontual.

## Estado

| Tecnologia | Uso |
| --- | --- |
| **Zustand v5** | Estado global do cliente — hoje usado só para favoritos (`useFavouritesStore`), com persistência em `localStorage` |
| Query params da URL (`next/navigation`) | Estado dos filtros de eventos (busca, tag, favoritos, cidade, datas) — deliberadamente fora do Zustand/`useState` para ser compartilhável por link |

## Dados e backend

| Tecnologia | Uso |
| --- | --- |
| API pública dedicada (`v3.api.eventoscafebugado.cafebugado.com.br`) | Fonte única de dados — NestJS + Prisma, somente leitura, repositório separado (`backendeventos-public-api`) |
| `fetch` nativo (sem client HTTP externo) | Chamadas HTTP, encapsuladas em `src/lib/api/eventosApi.js` |
| ~~Supabase~~ (`@supabase/ssr`, `@supabase/supabase-js`) | **Removido** na migração para Next.js — o frontend não fala mais direto com o banco |

## Observabilidade e analytics

| Tecnologia | Uso |
| --- | --- |
| **@sentry/nextjs** | Rastreamento de erros e exceções em produção |
| **@vercel/analytics** | Pageviews |
| **@vercel/speed-insights** | Métricas de performance |
| **Web Vitals** (via `WebVitalsReporter`) | LCP, FID/INP, CLS, TTFB |

## Testes e qualidade

| Tecnologia | Uso |
| --- | --- |
| **Vitest v4** | Test runner (testes unitários/integração) |
| **@testing-library/react**, **@testing-library/dom**, **@testing-library/user-event**, **@testing-library/jest-dom** | Testes de componentes React orientados a comportamento |
| **MSW (Mock Service Worker) v2** | Mock de chamadas de API nos testes (`src/test/mocks/`) |
| **Playwright** | Testes end-to-end (Chromium) |
| **Storybook v10** (+ `@storybook/addon-a11y`, `addon-docs`, `addon-vitest`, `addon-mcp`, `@chromatic-com/storybook`) | Catálogo de componentes, testes de acessibilidade e testes de interação integrados ao Vitest |
| **jsdom** | Ambiente DOM para os testes unitários |
| **@vitest/coverage-v8** | Relatório de cobertura |

## Qualidade de código e Git

| Tecnologia | Uso |
| --- | --- |
| **ESLint 9** (`eslint-config-next`, `eslint-plugin-prettier`, `eslint-plugin-storybook`) | Linting |
| **Prettier 3** | Formatação (sem ponto e vírgula, aspas simples, 2 espaços, trailing comma, 100 col) |
| **Husky 9** | Git hooks (`pre-commit`, `commit-msg`), instalado automaticamente via script `prepare` do `pnpm install` |
| **lint-staged** | Roda ESLint + Prettier só nos arquivos modificados no commit |
| **commitlint** (`@commitlint/cli`, `@commitlint/config-conventional`) | Valida mensagens de commit no padrão Conventional Commits |
| **EditorConfig** | Configuração básica de editor consistente entre a equipe |

## Build, deploy e CI/CD

| Tecnologia | Uso |
| --- | --- |
| **Vite** | Usado apenas como base de build do Storybook/Vitest (`@storybook/nextjs-vite`, `@vitejs/plugin-react`) — a aplicação em si builda via Next.js, não Vite |
| **Vercel** | Hospedagem e deploy (produção automática a cada push em `main`; preview automático em qualquer outra branch/PR) |
| **GitHub Actions** | CI/CD — workflows `ci`, `pr-developer`, `pr-main`, `release`, `codeql`, `pr-labeler` (ver [[CI CD e Deploy]]) |
| **Dependabot** | Atualização automática de dependências (visível nas branches `dependabot/*`) |

## Por que essas escolhas (contexto do CHANGELOG)

O projeto passou por uma reescrita completa de stack registrada no `CHANGELOG.md`:

- **Vite + React Router → Next.js 16 (App Router)**: para ganhar Server Components, rotas com data-fetching nativo, metadata/SEO declarativo e menos boilerplate manual de code-splitting.
- **Consumo direto do Supabase → API pública dedicada**: desacopla o frontend do banco, permitindo trocar/evoluir o backend sem tocar neste repositório; o app passa a ser estritamente um cliente de leitura.
- **@sentry/react → @sentry/nextjs**: SDK oficial com suporte a Server Components/instrumentation do Next.js.
- Como consequência dessas mudanças, o **painel administrativo inteiro** (RBAC, dashboards, moderação) e as **notificações em tempo real** (que dependiam do Supabase Realtime) foram **removidos** — decisões de negócio definitivas, não reintroduzidas na nova stack.

Veja também: [[Arquitetura]], [[API e Integrações]], [[Testes e Qualidade]].
