# API e Integrações

Como o Eventos Café Bugado consome dados externos, e como configurar as integrações localmente.

## A API pública de eventos

O app é **estritamente um cliente de leitura** de uma API pública dedicada, mantida em um repositório separado (`backendeventos-public-api`, NestJS + Prisma). Todos os endpoints consumidos são `GET` públicos, **sem necessidade de API key/autenticação**.

- **URL padrão de produção:** `https://v3.api.eventoscafebugado.cafebugado.com.br`
- **Configurável via:** `NEXT_PUBLIC_API_BASE_URL` (só precisa ser declarada para apontar para um backend local ou de staging)

### Camada de acesso (`src/lib/api/eventosApi.js`)

```js
apiGet(path, { params, context, next, ...fetchOptions })
```

- Monta a URL absoluta a partir da base configurada + `path` + `params` (query string).
- Por padrão usa `cache: 'no-store'` — os dados podem mudar a qualquer momento (novo evento, badge de "hoje"), então cada request busca o estado atual.
- Endpoints que toleram cache passam `next: { revalidate: N }` (mutuamente exclusivo com `no-store`).
- Toda chamada passa por `withRetry` (`src/lib/apiClient.js`) e é rotulada com um `context` (ex.: `'getFeaturedEvents'`) usado no relato de erro ao Sentry.

### Retry e timeout (`src/lib/apiClient.js`)

- **Timeout:** 15 segundos por tentativa.
- **Retries:** até 2 tentativas adicionais, com backoff exponencial (`1000ms * 2^tentativa`).
- Só re-tenta erros de **rede/timeout** — nunca erros de negócio (ex.: 404, 400). Reconhece tanto mensagens de erro do `fetch` do browser (`Failed to fetch`, `NetworkError`) quanto códigos de erro do `undici` (fetch nativo do Node usado nas funções serverless da Vercel: `ECONNRESET`, `ETIMEDOUT`, `UND_ERR_CONNECT_TIMEOUT`, etc.) — sem isso, instabilidade de rede no servidor nunca seria re-tentada.
- Ao esgotar as tentativas, chama `captureError` (Sentry) com o contexto e relança o erro original.

## Endpoints consumidos

### `src/services/eventService.js`

| Função | Endpoint | Cache |
| --- | --- | --- |
| `getFeaturedEvents(limit = 3)` | `GET /events/featured` | sem cache (`no-store`) |
| `getPublishedEvents({ cidade, modalidade, limit, offset })` | `GET /events/published` | sem cache |
| `getEventDetail(slugOrId)` | `GET /events/slug/:slug/detail` | `revalidate: 30` |
| `getTags()` | `GET /tags` | `revalidate: 300` |
| `getEventsTagsMap()` | `GET /events/tags-map` | `revalidate: 300` |
| `getRecommendedEvents(eventId, limit = 3)` | `GET /events/:id/recommended` | sem cache |
| `getContributors()` | `GET /contributors` | `revalidate: 600` |
| `getEventStats()` | `GET /events/stats/public` | `revalidate: 120` |

### `src/services/galleryService.js`

| Função | Endpoint | Observação |
| --- | --- | --- |
| `getGalleryEvents()` | `GET /gallery/albums/public` | Mapeia o payload da API (`{ id, evento_nome, evento_data, comunidade_nome, created_by_nome, created_at, fotos[] }`) para o shape esperado pelos componentes de galeria já existentes (`eventName`, `eventDate`, `community`, `createdBy`, `photos[]` com `thumb`/`caption`/`postedBy`/`postedAt`). Álbuns sem fotos são filtrados antes do mapeamento. Não há campo de thumbnail dedicado na API — reaproveita a mesma `url` da foto original. |

## Variáveis de ambiente

Ver `.env.example` na raiz do repositório. **Todas são opcionais** — o app funciona com os defaults de produção sem configurar nada:

| Variável | Default se omitida | Uso |
| --- | --- | --- |
| `NEXT_PUBLIC_API_BASE_URL` | `https://v3.api.eventoscafebugado.cafebugado.com.br` | Base da API pública de eventos. Só declare para apontar para um backend local (ex.: `http://localhost:3001`, cuidado com colisão de porta com o próprio frontend em `:3000`) ou de staging. |
| `NEXT_PUBLIC_SITE_URL` | `https://eventos.cafebugado.com.br` | Resolve URLs absolutas de metadata (`og:image`, canonical, sitemap). |
| `NEXT_PUBLIC_SENTRY_DSN` | (vazio → Sentry em no-op) | DSN do Sentry. Só ativa em produção (`NODE_ENV=production`); em dev fica sem-op mesmo se preenchida. Mesmo projeto/DSN do app antigo (que usava `VITE_SENTRY_DSN`). |

```bash
cp .env.example .env.local
```

## Sentry

- SDK: `@sentry/nextjs`.
- Ponto único de integração: `src/lib/sentry.js` (`captureError`, `captureMessage`) — usado por services, Server Components e error boundaries, para que o resto do código não precise saber que é Sentry por baixo.
- Bootstrap via convenção do Next.js: `src/instrumentation.js`, `src/instrumentation-client.js`, `src/sentry.server.config.js`, `src/sentry.edge.config.js`.
- `next.config.mjs` envolve a config com `withSentryConfig` (sem `org`/`project`/`authToken` configurados no repo — o upload de source maps é pulado, mas rotas de monitoramento e instrumentation continuam funcionando).

## Vercel Analytics, Speed Insights e Web Vitals

- `@vercel/analytics` e `@vercel/speed-insights` são componentes injetados diretamente no `layout.jsx` raiz (`<Analytics />`, `<SpeedInsights />`) — não requerem variável de ambiente própria, funcionam automaticamente em deploys na Vercel.
- `WebVitalsReporter.jsx` reporta métricas de Web Vitals (LCP, INP, CLS, TTFB) no cliente.

## Integrações removidas na migração

- **Supabase** (`@supabase/ssr`, `@supabase/supabase-js`) — o frontend não fala mais direto com o banco; toda leitura passa pela API dedicada.
- **Supabase Realtime** — usado para notificações em tempo real de novos eventos (`NewEventToast`), removido sem substituto na API nova.

## Content Security Policy relevante às integrações

O `connect-src` do CSP (`next.config.mjs`) libera explicitamente: a própria origem, a API de eventos, `vitals.vercel-insights.com`, `*.ingest.us.sentry.io`, `va.vercel-scripts.com`, `vercel.live` (widget de feedback da Vercel) e um WebSocket do Pusher (`wss://ws-us3.pusher.com`). Qualquer nova integração externa que faça `fetch`/WebSocket precisa ser adicionada aqui, ou o browser bloqueia a chamada.

Veja também: [[Arquitetura]], [[Stack Tecnológica]], [[Setup Local]].
