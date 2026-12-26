# Eventos Café Bugado

Bem-vindo à wiki do **Eventos Café Bugado** — a plataforma da Comunidade Café Bugado para descobrir e participar dos melhores eventos de tecnologia do Brasil.

**Site em produção:** [eventos.cafebugado.com.br](https://eventos.cafebugado.com.br)
**Repositório:** [github.com/Comunidade-Cafe-Bugado/eventos](https://github.com/Comunidade-Cafe-Bugado/eventos)

Esta wiki documenta o projeto de ponta a ponta: arquitetura, stack, funcionalidades, integrações, testes, CI/CD e o fluxo de trabalho da equipe. Use-a como ponto de partida para entrar no projeto.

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
- Página de contato com os canais da comunidade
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

## Contexto do projeto

- O site foi reescrito em 2026: saiu de Vite + React Router para **Next.js (App Router) + MUI + Zustand**.
- Os dados vêm de uma **API pública, somente leitura**. O frontend não acessa mais o Supabase.
- Não existe painel administrativo nem notificação em tempo real neste app.
- `SPRINT.md` e trechos do README ainda descrevem a integração com a API como desligada. Ela está ativa.

## Limitações conhecidas

| Limitação | Como contornar |
| --- | --- |
| O formulário de contato mostra sucesso, mas **não envia a mensagem** | Use o e-mail ou o WhatsApp da página de contato |
| O sitemap não lista os eventos, só as páginas fixas | Compartilhe o link direto do evento |
| Os favoritos ficam só no navegador | Eles não aparecem em outro aparelho |
| Um evento novo pode levar até 10 minutos para aparecer | Aguarde a atualização do cache |

## Autoria

- **Dario Reis** — [@darioreisjr](https://github.com/darioreisjr)
- **Julia Krisnarane** — [@krisnarane](https://github.com/krisnarane)
