| Integração | Para que serve | Acesso |
|---|---|---|
| [API de eventos](https://v3.api.eventoscafebugado.cafebugado.com.br/docs) | Eventos, tags, galeria e contribuintes | Somente leitura, sem chave |
| Sentry | Registro de erros em produção | `NEXT_PUBLIC_SENTRY_DSN` |
| Vercel Analytics e Speed Insights | Visitas e desempenho | Automático na Vercel |

## API de eventos

O código da API fica em outro repositório, o `backendeventos-public-api`.

| Função | Endpoint | Cache |
|---|---|---|
| `getFeaturedEvents` | `GET /events/featured` | 10 minutos |
| `getUpcomingEvents` | `GET /events/upcoming` | 10 minutos |
| `getEventDetail` | `GET /events/slug/:slug/detail` | 5 minutos |
| `getRecommendedEvents` | `GET /events/:id/recommended` | Sem cache |
| `getTags` | `GET /tags` | 10 minutos |
| `getEventsTagsMap` | `GET /events/tags-map` | 10 minutos |
| `getContributors` | `GET /contributors` | 10 minutos |
| `getEventStats` | `GET /events/stats/public` | 10 minutos |
| `getGalleryEvents` | `GET /gallery/albums/public` | 5 minutos |

Toda chamada passa por `apiGet`, em `src/lib/api/eventosApi.js`:

- **Tempo limite:** 15 segundos por tentativa.
- **Novas tentativas:** até 2, só para falhas de rede ou de tempo.
- **Erros:** vão para o Sentry e depois para a página, que decide o que mostrar.

Os dados da galeria têm nomes diferentes na API e nos componentes. A conversão está em `src/services/galleryService.js`.

## Sentry

Use `captureError` e `captureMessage`, de `src/lib/sentry.js`, em vez de chamar o Sentry diretamente. Ele só envia erros em produção.

## Adicionar uma integração

O site bloqueia endereços que não estão na política de segurança. Inclua o novo endereço em `connect-src`, no `next.config.mjs`.
