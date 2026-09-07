# Eventos Café Bugado

Bem-vindo à wiki do **Eventos Café Bugado** — a plataforma da Comunidade Café Bugado para descobrir e participar dos melhores eventos de tecnologia do Brasil.

**Site em produção:** [eventos.cafebugado.com.br](https://cafebugado.com.br)
**Repositório:** [github.com/cafebugado/eventos](https://github.com/cafebugado/eventos)

Esta wiki documenta o projeto de ponta a ponta: arquitetura, stack, funcionalidades, integrações, testes, CI/CD e o fluxo de trabalho da equipe. Ela foi gerada a partir de uma análise completa do código-fonte na branch `main` (commit `c2576fa`) e deve ser usada como principal ponto de referência para quem está entrando no projeto agora.

## O que é o projeto

O Eventos Café Bugado é uma aplicação web (com suporte a PWA/instalação mobile) que lista, filtra e detalha eventos de tecnologia — meetups, workshops, hackathons e conferências — organizados por comunidades e empresas parceiras. O app é **somente leitura**: todo o cadastro de eventos, tags, contribuintes e álbuns de fotos é feito em um backend dedicado, separado deste repositório. Não existe painel administrativo neste projeto — essa foi uma decisão de negócio definitiva.

Principais capacidades do produto:

- Listagem e busca de eventos com filtros (tag, cidade/modalidade, período, favoritos)
- Página de detalhe de evento com SEO/Open Graph dinâmico
- Visualização em calendário mensal, grade, lista e modo compacto
- Favoritar eventos (persistido no navegador, com migração automática do formato legado)
- Exportar evento para a agenda pessoal (arquivo `.ics`)
- Compartilhamento de eventos em redes sociais
- Galeria de fotos por álbum de comunidade/evento
- Página Sobre com estatísticas da comunidade e grade de contribuintes
- Formulário de contato
- Instalação como PWA (banner de instalar/atualizar, ícone, manifest, service worker)

## Como navegar nesta wiki

- **[[Arquitetura]]** — visão técnica de alto nível: renderização, fluxo de dados, decisões de design
- **[[Stack Tecnológica]]** — frameworks, bibliotecas e serviços usados e por quê
- **[[Estrutura do Projeto]]** — mapa comentado de todas as pastas de `src/`
- **[[Funcionalidades]]** — cada rota/página do app, o que ela faz e como busca dados
- **[[Componentes]]** — catálogo dos componentes reutilizáveis mais importantes
- **[[API e Integrações]]** — como o app consome a API pública de eventos, variáveis de ambiente, tratamento de erro/retry
- **[[Testes e Qualidade]]** — Vitest, Testing Library, MSW, Playwright, Storybook, cobertura mínima
- **[[CI CD e Deploy]]** — pipelines do GitHub Actions, release automático, deploy na Vercel, headers de segurança
- **[[Fluxo de Trabalho]]** — branches, Conventional Commits, git hooks, processo de PR
- **[[Setup Local]]** — como rodar o projeto na sua máquina, do zero
- **[[Troubleshooting]]** — soluções para os problemas mais comuns

## Estado atual do projeto (importante)

O repositório está em plena migração de stack, registrada no `CHANGELOG.md` como reescrita completa "em `feature/nextjs-mui-zustand-migration` desde 2026-08". A branch `main` analisada aqui **já reflete a stack nova**:

- Migração completa de **Vite + React Router** para **Next.js 16 (App Router) + MUI + Zustand + Storybook**
- O frontend não fala mais direto com o Supabase (`@supabase/ssr` foi removido) — todo o consumo de dados passa por uma **API pública dedicada, somente leitura** (`v3.api.eventoscafebugado.cafebugado.com.br`), acessada via `apiGet` (`src/lib/api/eventosApi.js`)
- `@sentry/react` foi trocado por `@sentry/nextjs`
- O painel administrativo (RBAC, dashboards, moderação) foi removido e não será portado
- As notificações em tempo real de novos eventos (que dependiam do Supabase Realtime) foram removidas, sem equivalente na API nova

Alguns arquivos de documentação dentro do repositório (`SPRINT.md`, `docs/SETUP_INICIAL.md`, `docs/TROUBLESHOOTING.md`) ainda descrevem um estado intermediário em que a integração com a API estava temporariamente desligada. **Isso já não é verdade no código atual**: `src/services/eventService.js` e `src/services/galleryService.js` existem e buscam dados reais da API de produção. Esta wiki documenta o comportamento real do código, não o texto desses documentos legados.

## Autoria

- **Dario Reis** — [@darioreisjr](https://github.com/darioreisjr)
- **Julia Krisnarane** — [@krisnarane](https://github.com/krisnarane)
