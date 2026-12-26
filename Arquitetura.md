# Arquitetura

Visão técnica de alto nível de como o Eventos Café Bugado é montado e como os dados fluem pelo sistema.

## Visão geral

```
┌─────────────────────┐        GET (somente leitura)        ┌─────────────────────────┐
│  Backend dedicado    │ ───────────────────────────────────▶ │  Eventos Café Bugado      │
│  (repo separado,     │  https://v3.api.eventoscafebugado.   │  (este repositório)       │
│  NestJS + Prisma)     │  cafebugado.com.br                   │  Next.js 16 App Router    │
│  gerencia eventos,    │                                      │  Server Components        │
│  tags, contribuintes, │                                      │  MUI + Zustand            │
│  álbuns de fotos      │                                      │                            │
└─────────────────────┘                                      └──────────────────────────┘
                                                                        │
                                                              ▼
                                                              Vercel (build + deploy
                                                              automático em `main`)
```

Não existe painel administrativo neste app nem escrita de dados: toda a gestão de conteúdo acontece em um backend/CMS dedicado, fora deste repositório. O app aqui só consome endpoints `GET` públicos e sem autenticação.

## Renderização: Server Components + ISR

O projeto usa o **App Router** do Next.js 16. Cada rota principal (`src/app/**/page.jsx`) é um **Server Component assíncrono**: busca os dados no servidor, pelos serviços de `src/services/`, e entrega o HTML pronto.

As páginas usam **ISR**: ficam no cache da Vercel e são refeitas no máximo uma vez por janela.

| Página | Janela |
| --- | --- |
| `/`, `/eventos`, `/favoritos`, `/sobre` | 10 minutos |
| `/eventos/[slug]`, `/galeria` | 5 minutos |
| `/contato` | Estática |

- **Não volte para `force-dynamic`:** ele executa a função e as chamadas à API a cada visita, e aumenta o consumo na Vercel.
- **Os tempos ficam em `src/constants/revalidate.js`.** O Next.js exige repetir o número em cada `page.jsx`, e um teste falha se os dois divergirem.
- **Não leia `searchParams` no servidor em `/eventos`.** Isso tornaria a rota dinâmica; os filtros funcionam no navegador.

Onde o React precisa de interatividade (formulários, filtros, modais, tema, favoritos), a árvore desce para um **Client Component** (`'use client'`), geralmente nomeado `*PageClient.jsx` (ex.: `EventsPageClient`, `GalleryPageClient`, `FavoritosPageClient`). O padrão do projeto é: **a página Server Component busca e passa os dados prontos via props; o componente client só recebe e renderiza/interage** — sem repetir fetch no cliente.

## Fluxo de dados de uma página típica

Exemplo — `/eventos`:

1. `src/app/eventos/page.jsx` (Server Component) chama, em paralelo via `Promise.allSettled`, `getUpcomingEvents()`, `getTags()` e `getEventsTagsMap()` (`src/services/eventService.js`).
2. Cada chamada passa por `apiGet` (`src/lib/api/eventosApi.js`), que monta a URL contra a API pública e delega a execução para `withRetry` (`src/lib/apiClient.js`), com timeout de 15s e até 2 retries com backoff exponencial em erros de rede/timeout.
3. Falhas em `getTags`/`getEventsTagsMap` **não derrubam a página** — é degradação graciosa: só o filtro por tag fica indisponível, e o erro é reportado ao Sentry via `captureError`. Falha em `getUpcomingEvents` retorna lista vazia e propaga o erro para a UI decidir o que exibir.
4. `EventsPageClient` (Client Component) recebe `events`, `tags`, `tagsMap` e `error` como props e orquestra os filtros via `useEventFilters` (estado guardado na própria URL, não em `useState`).

Padrão parecido se repete em `/`, `/sobre`, `/galeria`, `/favoritos` e `/eventos/[slug]`.

## Tratamento de erro em camadas

- **Nível de chamada HTTP**: `withRetry` distingue erro de rede/timeout (retenta) de erro de negócio (não retenta, propaga na hora) e sempre reporta ao Sentry via `captureError` antes de relançar.
- **Nível de página**: cada seção da UI decide se um erro é "fatal" (propaga para o `error.jsx` da rota) ou "degradável" (renderiza com dado vazio/fallback e loga o erro). Ex.: em `/`, falha ao buscar `featuredEvents` zera a seção mas não quebra a Home; em `/eventos/[slug]`, um 404 da API vira `notFound()` do Next.js e qualquer outro erro propaga para o `error.jsx` da rota.
- **Nível de rota (Next.js)**: cada segmento de rota tem seus próprios `loading.jsx` e `error.jsx` nativos do App Router (`src/app/eventos/loading.jsx`, `src/app/eventos/error.jsx`, `src/app/eventos/[slug]/error.jsx`, etc.), além de um `global-error.jsx` na raiz para falhas não capturadas em nenhum nível abaixo.

## Estado global e persistência no cliente

- **Zustand** (`src/store/useFavouritesStore.js`) guarda a lista de eventos favoritados, persistida em `localStorage` via middleware `persist`. O store inclui uma camada de compatibilidade (`legacyAwareStorage`) que migra silenciosamente o formato antigo de favoritos (array puro, do app anterior em Vite/React Router) para o novo formato com envelope do `zustand/persist`, preservando os favoritos dos usuários no cutover de stack.
- **Filtros de eventos** (busca, tag, favoritos, cidade, período) não vivem em `useState`: `useEventFilters` (`src/hooks/useEventFilters.js`) lê e escreve os filtros como *query params* da própria URL (`?q=&tag=&fav=&from=&to=&local=`), usando `next/navigation`. Isso torna a listagem filtrada compartilhável por link e faz o botão "voltar" do navegador funcionar como esperado. Qualquer mudança de filtro reseta a paginação para a página 1.
- **Tema claro/escuro** usa o sistema de `colorSchemes` do MUI (`cssVariables: { colorSchemeSelector: 'data-mui-color-scheme' }`), inicializado no `<head>` via `InitColorSchemeScript` para evitar flash de tema errado, com persistência própria do MUI.

## Design system

A identidade visual "Café Bugado" foi portada do app antigo (que usava variáveis CSS) para tokens consumidos pelo tema do MUI:

- `src/theme/tokens/colors.json` guarda a escala de cor **vivo-violeta** no formato de Design Tokens (`{ "500": { value, type } }`).
- `src/theme/tokens/vivoVioleta.js` achata esse JSON num mapa simples degrau → hex, usado tanto pelo `theme.js` (paleta MUI) quanto em lugares fora do MUI que precisam da mesma cor sem depender do `ThemeProvider` (favicon, `theme_color` do manifest PWA, telas de erro).
- `src/theme/theme.js` define paleta (modo claro e escuro), tipografia (família DM Sans, self-hosted via `next/font/google`) e overrides de componente (`borderRadius` diferente para cards vs. botões/inputs), documentando explicitamente de onde cada valor veio (antigo `DESIGN.md`/`variables.css`).

## Segurança

`next.config.mjs` declara manualmente os security headers que o app antigo servia via `nginx.conf` (Next.js/Vercel não passa pelo nginx): `X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`, `Referrer-Policy`, `Permissions-Policy` e uma `Content-Security-Policy` restritiva — com exceções pontuais e documentadas para o widget de feedback da Vercel (`vercel.live`) e para os endpoints de analytics/Sentry/API. O CI (`ci.yml`) inclusive valida que esses headers continuam presentes no arquivo a cada push.

## PWA

O app é instalável como Progressive Web App:

- `src/app/manifest.js` gera `/manifest.webmanifest` dinamicamente (convenção nativa do App Router, substitui o `manifest.json` estático do app antigo), com ícones em várias resoluções, atalhos (`shortcuts`) para Home e Eventos.
- `src/lib/pwa.js` + `src/hooks/usePwa.js` cuidam do ciclo de vida do service worker (`public/sw.js`): registro em produção, captura do evento `beforeinstallprompt`, prompt de instalação e detecção de app já instalado.
- Fora de produção (`next dev`), o service worker é ativamente **desregistrado** e os caches que ele criou são limpos — uma correção deliberada para que o SW cache-first não "prenda" código antigo durante o desenvolvimento local.
- `PwaInstallBanner` e `PwaUpdateBanner` (componentes client) dão a UI de "instalar app" e "nova versão disponível".

## Observabilidade

- **Sentry** (`@sentry/nextjs`) captura exceções e mensagens via um wrapper único (`src/lib/sentry.js`, funções `captureError`/`captureMessage`) usado consistentemente em services, Server Components e error boundaries — assim os call sites não precisam saber que é Sentry por baixo. Configurado via `src/instrumentation.js`, `src/instrumentation-client.js`, `src/sentry.server.config.js` e `src/sentry.edge.config.js` (convenção do Next.js). Em desenvolvimento, sem `NEXT_PUBLIC_SENTRY_DSN`, fica em no-op.
- **Vercel Analytics** e **Speed Insights** são injetados no `layout.jsx` (`<Analytics />`, `<SpeedInsights />`).
- **Web Vitals** são reportados por `WebVitalsReporter` (componente client) no layout raiz.

Veja também: [[Stack Tecnológica]], [[API e Integrações]], [[Estrutura do Projeto]].
