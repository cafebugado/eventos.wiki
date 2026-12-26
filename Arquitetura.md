O Eventos é uma aplicação Next.js que só lê dados. O cadastro de eventos, tags e álbuns é feito em outro sistema, e o conteúdo chega por uma [API pública](https://v3.api.eventoscafebugado.cafebugado.com.br/docs).

## Tecnologias

| Área | Tecnologia |
|---|---|
| Aplicação | Next.js 16 (App Router) e React 19 |
| Interface | MUI e Emotion |
| Estado | Zustand, só para os favoritos |
| Erros e métricas | Sentry, Vercel Analytics e Speed Insights |
| Testes | Vitest, Testing Library, MSW, Playwright e Storybook |

## Pastas

| Caminho | Conteúdo |
|---|---|
| `src/app/` | Uma pasta por rota, com página, carregamento e erro |
| `src/components/` | [Componentes](Componentes) reutilizáveis |
| `src/services/` | Chamadas à API |
| `src/lib/` | Acesso HTTP, Sentry e instalação do aplicativo |
| `src/hooks/` | Filtros, paginação, modo de visualização e outros |
| `src/store/` | Favoritos |
| `src/theme/` | Cores, tipografia e estilo dos componentes |
| `src/constants/` | Navegação e tempos de cache |
| `src/utils/` | Datas, agenda, local e texto dos eventos |
| `e2e/` | Testes de ponta a ponta |

## Como uma página carrega

1. A página busca os dados no servidor, pelos serviços de `src/services/`.
2. O HTML pronto fica no cache da Vercel.
3. Os componentes `*PageClient.jsx` cuidam da interação no navegador, sem buscar os dados de novo.

| Página | Tempo de cache |
|---|---|
| `/`, `/eventos`, `/favoritos` e `/sobre` | 10 minutos |
| `/eventos/[slug]` e `/galeria` | 5 minutos |
| `/contato` | Estática |

## Decisões principais

- **Não use `force-dynamic`.** Ele consulta a API a cada visita e aumenta o consumo na Vercel.
- **Os tempos de cache ficam em `src/constants/revalidate.js`.** O Next.js exige repetir o número em cada `page.jsx`, e um teste falha se eles divergirem.
- **Não leia `searchParams` no servidor em `/eventos`.** Isso desligaria o cache. Os filtros vivem no endereço e são aplicados no navegador.
- **Uma falha parcial não derruba a página.** Se as tags não carregarem, os eventos continuam aparecendo.
- **Os favoritos usam o `localStorage`.** `useFavouritesStore` também converte o formato do site antigo.
- **O tema vem de `src/theme/theme.js`.** Prefira a propriedade `sx` e os tokens do tema a cores fixas.

## Aplicativo instalável

O manifesto está em `src/app/manifest.js`, e o service worker, em `public/sw.js`. Em desenvolvimento, ele é removido de propósito, para não mostrar código antigo.
