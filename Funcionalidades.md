# Funcionalidades

Detalhamento de cada rota do app: o que ela mostra, quais dados busca e como se comporta em caso de erro.

## `/` — Home

**Arquivo:** `src/app/page.jsx`

- Seção hero com título/descrição institucional da comunidade.
- `UpcomingEvents` — eventos em destaque, vindos de `getFeaturedEvents()`. Se a busca falhar, a seção renderiza vazia com `hasError=true` (degradação graciosa) em vez de quebrar a Home inteira.
- `Testimonials` — depoimentos da comunidade em layout de grid.
- Busca `getFeaturedEvents()` e `getEventsTagsMap()` em paralelo (`Promise.all`); falha nas tags não afeta a listagem de eventos, só os chips de tag ficam indisponíveis.

## `/eventos` — Listagem de eventos

**Arquivos:** `src/app/eventos/page.jsx` (Server Component) + `EventsPageClient.jsx` (Client Component)

- Busca `getUpcomingEvents()`, `getTags()` e `getEventsTagsMap()` via `Promise.allSettled` — falha em tags é reportada ao Sentry mas não impede a listagem; falha na busca de eventos retorna array vazio e sinaliza `error` para a UI mostrar estado de erro com opção de retry (`router.refresh()`).
- No cliente: eventos passados são filtrados e a lista é ordenada por data (`sortEventsByDate`/`isEventPast`, `src/utils/eventDate.js`).
- **Filtros** (`EventsFilters`, estado na URL via `useEventFilters`): busca por texto, tag, cidade/modalidade, período (data inicial/final), "somente favoritos". A busca (`q`) filtra a lista já carregada no cliente — a API atual retorna erro 400 se receber parâmetro de busca nesse endpoint, então o termo nunca é repassado ao backend.
- **Modos de visualização** (`useViewMode`): grade, lista, compacto e calendário mensal (`CalendarView`).
- **Paginação** (`usePagination`): 9 itens por página em telas maiores, 6 no mobile; qualquer mudança de filtro volta para a página 1.
- Favoritar direto no card (`FavouriteEventButton`), integrado ao `useFavouritesStore`.

## `/eventos/[slug]` — Detalhe do evento

**Arquivo:** `src/app/eventos/[slug]/page.jsx`

- Busca `getEventDetail(slug)` com cache de 5 minutos e `React.cache()` para deduplicar a chamada entre `generateMetadata` e a própria página (evita 2 requests idênticos no mesmo request HTTP).
- Se a API retornar 404, a página chama `notFound()` do Next.js (renderiza o `not-found.jsx`); qualquer outro erro propaga para o `error.jsx` da rota.
- **SEO dinâmico**: título, descrição (truncada a partir da descrição rica do evento), Open Graph e Twitter Card gerados por evento via `generateMetadata`, com URL canônica.
- Mostra: imagem, badge "Encerrado" (se `isEventPast`) ou período, tags do evento, título, descrição rica (`RichText`), grid de informações (data, horário, dia da semana, modalidade), localização (`EventLocation`, com mapa quando aplicável).
- **`EventActions`** (Client Component isolado): botão "Participar do Evento" (desabilitado se encerrado), favoritar, exportar para calendário (`.ics`, via `AddToCalendarButton`) e compartilhar (`ShareButtons`) — só aparecem se o evento ainda não passou.
- **`EventRecommendations`**: recomendações de outros eventos relacionados, carregadas via `getRecommendedEvents`, com lazy load baseado em `IntersectionObserver` (`useInViewport`).

## `/sobre` — Sobre a comunidade

**Arquivo:** `src/app/sobre/page.jsx`

- `AboutFeatures` — blocos institucionais + contador animado (`StatCounter`/`useCountUp`) com o total de eventos, vindo de `getEventStats()`.
- `ContributorsGrid` — grade de contribuintes da comunidade, vinda de `getContributors()`.
- Ambas as buscas usam `Promise.allSettled`; falha em qualquer uma é reportada ao Sentry e a seção correspondente renderiza com dado vazio/nulo, sem derrubar a página.

## `/galeria` — Galeria de fotos

**Arquivo:** `src/app/galeria/page.jsx` + `GalleryPageClient.jsx`

- Busca `getGalleryEvents()` (`src/services/galleryService.js`), que consome `GET /gallery/albums/public` e faz o mapeamento de campos do payload da API (português/snake_case: `evento_nome`, `evento_data`, `comunidade_nome`, `fotos[].legenda`, etc.) para o shape esperado pelos componentes já existentes (inglês/camelCase: `eventName`, `photos[].caption`, etc.) — assim os componentes de UI (construídos antes do contrato da API existir) não precisaram ser reescritos.
- Álbuns sem nenhuma foto são filtrados antes de chegar na UI.
- `GalleryEventCard` mostra a primeira foto do álbum como capa; clicar abre `GalleryPhotoModal` (lightbox próprio — exceção intencional ao sistema de `Modal` compartilhado do resto do app, por causa das necessidades específicas de navegação entre fotos).
- Falha na busca é reportada ao Sentry e a página renderiza lista vazia (sem estado vazio dedicado ainda — comportamento aceito, não regressivo).

## `/favoritos` — Eventos favoritados

**Arquivo:** `src/app/favoritos/page.jsx` + `FavoritosPageClient.jsx`

- Os favoritos em si vêm inteiramente do `localStorage` (via `useFavouritesStore`) — nenhuma chamada de API busca "favoritos" no servidor.
- O único dado buscado no servidor é `getEventsTagsMap()`, para os chips de tag aparecerem corretamente no `EventsGrid` reaproveitado.
- Página marcada com `robots: { index: false, follow: true }` (não deve ser indexada por buscadores, por ser conteúdo pessoal do visitante).
- Aparece no menu de navegação apenas quando o usuário já tem pelo menos 1 favorito (ver `Header.jsx`).

## `/contato` — Contato

**Arquivo:** `src/app/contato/page.jsx` + `ContactForm.jsx`

- Página estática (sem busca de dados assíncrona no servidor).
- Cartões com e-mail (`comunidade.cafebugado@gmail.com`), WhatsApp e localização (atendimento remoto para todo o Brasil).
- `ContactForm` — valida os campos e mostra sucesso, mas **não envia a mensagem**. A solução está em discussão na [issue 430](https://github.com/Comunidade-Cafe-Bugado/eventos/issues/430) e no [PR 429](https://github.com/Comunidade-Cafe-Bugado/eventos/pull/429).

## Roteamento, SEO e infraestrutura de página

- **`sitemap.js`** — gera `/sitemap.xml` dinamicamente, hoje só com as rotas estáticas (`/`, `/eventos`, `/sobre`, `/galeria`, `/contato`); não inclui uma entrada por evento individual.
- **`robots.js`** — gera `/robots.txt`, libera tudo (`allow: '/'`) e aponta para o sitemap. Sem regra de admin a bloquear, já que não existe painel admin neste app.
- **`not-found.jsx`** — página 404 customizada.
- **`error.jsx` / `global-error.jsx`** — error boundaries de rota e de aplicação.
- **`loading.jsx`** (raiz e por rota) — skeletons/estado de carregamento nativos do App Router.

## Navegação global

Definida em `src/constants/navigation.js` (`NAVIGATION_ITEMS`): Início, Sobre, Eventos, Galeria, Favoritos (condicional) e Contato — usada tanto no `Header` (desktop) quanto no `MobileNav` (mobile).

Veja também: [[Componentes]], [[API e Integrações]], [[Arquitetura]].
