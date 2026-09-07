# Estrutura do Projeto

Mapa comentado de todas as pastas relevantes do repositório (estado atual do código em `main`).

```
eventos/
├── .github/workflows/     # Pipelines de CI/CD (ver CI CD e Deploy)
├── .husky/                # Git hooks (pre-commit, commit-msg)
├── .storybook/             # Configuração do Storybook (main.js, preview.jsx)
├── docs/                  # Documentação de processo (setup, fluxo de trabalho, operações, branch protection, troubleshooting, contribuindo)
├── e2e/                   # Testes end-to-end (Playwright)
├── public/                # Arquivos estáticos: ícones PWA, logo, service worker (sw.js)
├── src/
│   ├── app/               # Rotas (App Router)
│   ├── components/        # Componentes reutilizáveis
│   ├── constants/         # Constantes da aplicação (navigation.js)
│   ├── hooks/              # Custom hooks
│   ├── lib/                # Configurações e infraestrutura (API client, Sentry, PWA)
│   ├── services/           # Serviços de leitura da API dedicada
│   ├── store/               # Estado global (Zustand)
│   ├── test/                 # Infraestrutura de testes (setup, mocks MSW)
│   ├── theme/                # Tema MUI e design tokens
│   ├── utils/                 # Funções utilitárias puras
│   ├── instrumentation.js / instrumentation-client.js   # Bootstrap do Sentry (convenção Next.js)
│   └── sentry.server.config.js / sentry.edge.config.js  # Configuração do Sentry por runtime
├── CHANGELOG.md            # Histórico de versões (Keep a Changelog)
├── SPRINT.md               # Documento de planejamento de sprint (pode ficar desatualizado — ver nota na Home)
├── README.md
├── next.config.mjs         # Config do Next.js + security headers + wrapper do Sentry
├── vitest.config.js        # Config do Vitest (unit + Storybook test)
├── playwright.config.js    # Config do Playwright (E2E)
├── eslint.config.mjs
├── commitlint.config.js
├── .env.example
└── package.json
```

## `src/app/` — Rotas (App Router)

Cada rota segue a convenção do Next.js: `page.jsx` (Server Component de dados), opcionalmente `loading.jsx` e `error.jsx` próprios, e um `*PageClient.jsx`/subcomponentes para a parte interativa.

| Rota | Arquivos principais |
| --- | --- |
| `/` (Home) | `page.jsx`, `page.test.jsx` |
| `/eventos` | `page.jsx`, `EventsPageClient.jsx`, `loading.jsx`, `error.jsx` |
| `/eventos/[slug]` | `page.jsx` (detalhe + `generateMetadata`), `BackToEventsButton.jsx`, `EventActions.jsx`, `loading.jsx`, `error.jsx` |
| `/sobre` | `page.jsx`, `loading.jsx`, `error.jsx` |
| `/galeria` | `page.jsx`, `GalleryPageClient.jsx`, `loading.jsx`, `error.jsx` |
| `/favoritos` | `page.jsx`, `FavoritosPageClient.jsx` |
| `/contato` | `page.jsx`, `ContactForm.jsx` |

Arquivos especiais na raiz de `src/app/`:

- `layout.jsx` — layout raiz: fonte, `ThemeRegistry`, `Header`, `Footer`, `MobileNav`, banners de PWA, `WebVitalsReporter`, `<Analytics />`/`<SpeedInsights />`, metadata padrão do site.
- `error.jsx` / `global-error.jsx` — error boundaries de rota e de aplicação inteira.
- `loading.jsx` — fallback de carregamento raiz.
- `not-found.jsx` — página 404 customizada.
- `manifest.js`, `robots.js`, `sitemap.js` — geração dinâmica de manifest PWA, `robots.txt` e `sitemap.xml` (convenções nativas do App Router).
- `globals.css` — estilos globais mínimos.

## `src/components/` — Componentes reutilizáveis

Componentes de UI compartilhados entre rotas. Destaques (catálogo completo em [[Componentes]]):

- `Header.jsx`, `Footer.jsx`, `MobileNav.jsx` — casca da aplicação.
- `EventCard.jsx`, `EventRowCompact.jsx`, `EventsGrid.jsx`, `EventsFilters.jsx`, `FilterModal.jsx`, `SearchModal.jsx`, `Pagination.jsx`, `ViewToggle.jsx` — listagem/filtro de eventos.
- `CalendarView/` — subpasta com a visualização de calendário mensal (`CalendarView.jsx`, `CalendarDay.jsx`, `CalendarDayModal.jsx`, `CalendarEventItem.jsx`).
- `Modal/` — sistema de modal compartilhado (`Modal.jsx`, `ConfirmModal.jsx`) usado pela maior parte do app; a exceção intencional é `GalleryPhotoModal` (lightbox de fotos, com necessidades próprias de UX).
- `gallery/` — `GalleryEventCard.jsx`, `GalleryPhotoModal.jsx`.
- `FavouriteEventButton.jsx`, `AddToCalendarButton.jsx`, `ShareButtons.jsx`, `SocialIcons.jsx` — ações sobre um evento.
- `PwaInstallBanner.jsx`, `PwaUpdateBanner.jsx`, `WebVitalsReporter.jsx` — infraestrutura de PWA/observabilidade renderizada no layout raiz.
- `ThemeToggleSwitch.jsx` — alternância claro/escuro.
- `AboutFeatures.jsx`, `ContributorsGrid.jsx`, `Testimonials.jsx`, `StatCounter.jsx`, `UpcomingEvents.jsx`, `EventRecommendations.jsx` — seções de conteúdo (Home/Sobre).
- `RichText.jsx` — renderização seguro de descrições de evento com formatação.
- `BackButton.jsx`, `ComingSoonButton.jsx`, `PageLoader.jsx`, `RouteError.jsx` — utilitários de UI genéricos.

Muitos componentes têm `.stories.jsx` (Storybook) e/ou `.test.jsx` (Vitest + Testing Library) ao lado.

## `src/services/` — Camada de leitura da API

- `eventService.js` — todas as chamadas relacionadas a eventos, tags, contribuintes e estatísticas (`getFeaturedEvents`, `getPublishedEvents`, `getEventDetail`, `getTags`, `getEventsTagsMap`, `getRecommendedEvents`, `getContributors`, `getEventStats`).
- `galleryService.js` — busca álbuns da galeria e faz o *mapeamento* do payload da API (português/snake_case) para o shape que os componentes de galeria já esperavam (inglês/camelCase), sem precisar reescrever componentes já testados.

Cada serviço tem seu `*.test.js` correspondente, usando MSW para mockar a API.

## `src/hooks/` — Custom hooks

| Hook | Responsabilidade |
| --- | --- |
| `useEventFilters.js` | Filtros de eventos guardados na URL (busca, tag, favoritos, cidade, período) |
| `useMediaQuery.js` | Breakpoints responsivos |
| `usePagination.js` | Paginação de listas |
| `useEventCountdown.js` | Contagem regressiva até o início de um evento |
| `useCountUp.js` | Animação de contagem numérica (usado em `StatCounter`) |
| `useInViewport.js` | Detecção de elemento visível na viewport (lazy load) |
| `usePwa.js` | Ciclo de vida do service worker e prompt de instalação PWA |
| `useViewMode.js` | Alternância entre modos de visualização (grade/lista/compacto) |

## `src/lib/` — Infraestrutura e configuração

- `api/eventosApi.js` — wrapper `apiGet` que monta a URL contra a API pública e delega para `withRetry`.
- `apiClient.js` — `withRetry`: timeout + retry com backoff exponencial, distinguindo erro de rede/timeout de erro de negócio; reporta ao Sentry antes de relançar.
- `sentry.js` — `captureError`/`captureMessage`, ponto único de integração com o Sentry usado no resto da app.
- `pwa.js` — registro/desregistro do service worker, detecção de instalação, captura do prompt `beforeinstallprompt`.

## `src/store/` — Estado global

- `useFavouritesStore.js` — único store Zustand do projeto hoje; guarda favoritos com persistência em `localStorage` e compatibilidade com o formato legado do app antigo.

## `src/theme/` — Design system

- `theme.js` — tema MUI (paleta light/dark, tipografia, overrides de componente).
- `ThemeRegistry.jsx` — registry de estilos do MUI para SSR no App Router.
- `tokens/colors.json` — tokens de cor "vivo-violeta" no formato Design Tokens.
- `tokens/vivoVioleta.js` — versão achatada dos tokens (degrau → hex) para uso fora do MUI.

## `src/utils/` — Funções utilitárias puras

| Utilitário | Responsabilidade |
| --- | --- |
| `eventDate.js` | Parse/formatação de datas de evento (formato `DD/MM/YYYY`), verificação de evento passado |
| `calendarExport.js` | Geração de arquivo `.ics` para exportar evento para agenda pessoal |
| `eventLocationOptions.js` | Opções de localização/cidade para filtros |
| `richText.js` | Sanitização/parsing de texto rico das descrições de evento |
| `urlSearchParams.js` | Helpers para atualizar query params preservando os demais filtros |

## `src/test/` — Infraestrutura de testes

- `setup.js` — setup global do Vitest (jest-dom, etc.).
- `mocks/handlers.js`, `mocks/server.js` — handlers e servidor MSW para simular a API nos testes.

## `e2e/` — Testes end-to-end (Playwright)

- `app.spec.js`, `favoritos.spec.js`, `mobile-nav.spec.js`, `pwa.spec.js`.

## `docs/` — Documentação de processo

Pasta com guias operacionais do dia a dia da equipe (setup inicial, fluxo de trabalho Git, runbook de operações, regras de proteção de branch, troubleshooting, guia de contribuição). Resumidos e atualizados nesta wiki em [[Setup Local]], [[Fluxo de Trabalho]] e [[Troubleshooting]].

Veja também: [[Arquitetura]], [[Componentes]], [[Funcionalidades]].
