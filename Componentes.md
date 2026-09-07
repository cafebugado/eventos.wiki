# Componentes

Catálogo dos componentes reutilizáveis mais importantes em `src/components/`. Para o inventário completo de arquivos, veja [[Estrutura do Projeto]]. Muitos componentes têm Storybook (`.stories.jsx`) — rode `pnpm storybook` para explorá-los interativamente.

## Casca da aplicação

| Componente | Descrição |
| --- | --- |
| `Header.jsx` | Barra de navegação fixa (`AppBar`), com blur no fundo e destaque de rota ativa. Prefetch de rotas é automático via `next/link` (substitui um mapa manual de prefetch do app antigo). Em telas pequenas, esconde a navegação e o toggle de tema, que passam a viver no `MobileNav`. |
| `Footer.jsx` | Rodapé do site. |
| `MobileNav.jsx` | Navegação flutuante mobile (equivalente ao antigo `FloatingMenu`), com os itens de `NAVIGATION_ITEMS` e o toggle de tema. |
| `ThemeToggleSwitch.jsx` | Alternância entre modo claro/escuro, usando `useColorScheme` do MUI. |

## Listagem e filtro de eventos

| Componente | Descrição |
| --- | --- |
| `EventCard.jsx` | Card de evento reutilizável, com variantes (`compact`/outras), badges de modalidade (Presencial/Online/Híbrido), contagem regressiva (`useEventCountdown`) e botão de favoritar embutido. |
| `EventRowCompact.jsx` | Variante em linha do evento, para o modo de visualização "lista". |
| `EventsGrid.jsx` | Orquestra a renderização da lista de eventos nos diferentes `viewMode` (grade/lista/compacto/calendário), estados de loading/erro e retry. |
| `EventsFilters.jsx` | Barra de filtros: busca, tag, cidade/modalidade, período, alternância de `viewMode`, contador de filtros ativos, botão para abrir `FilterModal`. |
| `FilterModal.jsx` | Modal com os filtros avançados (tag, localização, período) para telas pequenas. |
| `SearchModal.jsx` | Campo de busca em modal, com foco automático ao abrir. |
| `ViewToggle.jsx` | Alternância visual entre modos de visualização. |
| `Pagination.jsx` | Paginação da listagem de eventos. |
| `EventLocation.jsx` | Exibição de endereço/cidade/estado/modalidade do evento, com link para mapa quando aplicável. |
| `EventRecommendations.jsx` | Recomendações de eventos relacionados, com lazy load via `IntersectionObserver`. |

## `CalendarView/` — Visualização em calendário

| Componente | Descrição |
| --- | --- |
| `CalendarView.jsx` | Monta a grade mensal (células do mês anterior/atual/seguinte) e navegação entre meses. |
| `CalendarDay.jsx` | Célula de um dia individual, com indicação de eventos naquele dia. |
| `CalendarDayModal.jsx` | Modal com a lista completa de eventos de um dia, ao clicar numa célula. |
| `CalendarEventItem.jsx` | Item de evento dentro da célula/modal do calendário. |

## Sistema de modal

| Componente | Descrição |
| --- | --- |
| `Modal/Modal.jsx` | Modal base compartilhado por (quase) todo o app, com ARIA completo. |
| `Modal/ConfirmModal.jsx` | Variante de confirmação (sim/não). |
| `gallery/GalleryPhotoModal.jsx` | Lightbox de fotos da galeria — **exceção intencional** ao sistema de `Modal` compartilhado, por causa da navegação própria entre fotos de um álbum. |

## Ações sobre um evento

| Componente | Descrição |
| --- | --- |
| `FavouriteEventButton.jsx` | Botão de favoritar/desfavoritar, integrado ao `useFavouritesStore`. |
| `AddToCalendarButton.jsx` | Gera e baixa um arquivo `.ics` do evento (`src/utils/calendarExport.js`). |
| `ShareButtons.jsx` | Botões de compartilhamento em redes sociais, com texto/URL montados a partir dos dados do evento. |
| `SocialIcons.jsx` | Ícones de redes sociais (usados no Footer/Sobre). |

## Galeria

| Componente | Descrição |
| --- | --- |
| `gallery/GalleryEventCard.jsx` | Card de álbum: mostra a primeira foto como capa, nome do evento/comunidade e data da última foto postada. |
| `gallery/GalleryPhotoModal.jsx` | Lightbox de navegação entre as fotos de um álbum. |

## PWA e observabilidade (renderizados no layout raiz)

| Componente | Descrição |
| --- | --- |
| `PwaInstallBanner.jsx` | Banner de "instalar app", condicionado a `usePwa()` detectar que a instalação é possível. |
| `PwaUpdateBanner.jsx` | Banner de "nova versão disponível", aciona `skipWaiting` no service worker. |
| `WebVitalsReporter.jsx` | Reporta métricas Web Vitals (LCP, INP, CLS, TTFB). |

## Conteúdo institucional

| Componente | Descrição |
| --- | --- |
| `AboutFeatures.jsx` | Blocos de destaque da página Sobre, incluindo o `StatCounter` de total de eventos. |
| `ContributorsGrid.jsx` | Grade de contribuintes da comunidade. |
| `Testimonials.jsx` | Depoimentos, em layout de grid. |
| `UpcomingEvents.jsx` | Seção "próximos eventos" da Home. |
| `StatCounter.jsx` | Contador numérico animado (usa `useCountUp`). |

## Utilitários de UI

| Componente | Descrição |
| --- | --- |
| `RichText.jsx` | Renderiza com segurança a descrição rica (HTML/markdown) de um evento. |
| `BackButton.jsx` | Botão de voltar genérico. |
| `ComingSoonButton.jsx` | Botão desabilitado/placeholder para funcionalidades ainda não lançadas (ex.: "Entrar", "Criar conta" no Header). |
| `PageLoader.jsx` | Indicador de carregamento de página. |
| `RouteError.jsx` | UI compartilhada usada pelos `error.jsx` de rota. |

Veja também: [[Funcionalidades]], [[Estrutura do Projeto]], [[Testes e Qualidade]] (para como cada componente é testado/documentado no Storybook).
