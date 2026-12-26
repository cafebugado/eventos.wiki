## Comandos

| Comando | O que faz |
|---|---|
| `pnpm test` | Roda os testes a cada mudança |
| `pnpm test:run` | Roda uma vez os testes unitários e de componentes |
| `pnpm test:coverage` | Roda os testes e mede a cobertura |
| `pnpm test:e2e` | Roda os testes de ponta a ponta |

Na primeira vez, instale o navegador dos testes com `pnpm exec playwright install chromium`.

## Tipos de teste

| Tipo | Ferramenta | Onde fica |
|---|---|---|
| Unitário e de página | Vitest e Testing Library | `*.test.js` e `*.test.jsx`, ao lado do código |
| Componentes no navegador | Storybook com Vitest | `*.stories.jsx` |
| Ponta a ponta | Playwright | `e2e/` |

As respostas da API são simuladas pelo MSW, em `src/test/mocks/`.

## Cobertura mínima

| Linhas | Instruções | Funções | Desvios |
|---|---|---|---|
| 55% | 55% | 50% | 48% |

Abaixo disso, o CI falha.

## Cuidados

- **Não use datas próximas nos testes.** Um evento com data fixa vira passado e derruba o CI. Use uma data distante ou `vi.setSystemTime`.
- **Os testes de ponta a ponta não rodam no CI.** Rode-os localmente ao mudar navegação, favoritos ou instalação.
