Para contribuir, você precisa fazer parte do time `eventos`. Chame um dos líderes do projeto, listados no [guia de contribuição da comunidade](https://github.com/Comunidade-Cafe-Bugado/.github/blob/main/CONTRIBUTING.md), que também explica como entrar.

## Branches

| Branch | Para que serve | Aprovações | Tipo de merge |
|---|---|---|---|
| `main` | Produção | 2 | Merge commit |
| `develop` | Desenvolvimento | 1 | Squash |

A `main` só aceita pull requests que vêm da `develop`.

## Passo a passo

1. Crie sua branch a partir da `develop`:
   ```bash
   git switch develop
   git pull
   git switch -c feat/nome-curto
   ```
2. Faça a mudança e siga a [conferência local](Desenvolvimento#antes-de-abrir-um-pull-request).
3. Envie a branch e abra o pull request para a `develop`.
4. Preencha a descrição, o tipo de mudança e a issue relacionada.
5. Confira a página no Preview do Vercel.
6. Responda à revisão. Se o código mudar depois da aprovação, ele precisa ser aprovado de novo.

A branch é apagada sozinha depois do merge.

## Mensagens de commit

Use `tipo(escopo): descrição`, em minúsculas e sem ponto final. O escopo é opcional, e a descrição tem até 72 caracteres.

| Tipo | Quando usar | Exemplo |
|---|---|---|
| `feat` | Funcionalidade nova | `feat(eventos): adiciona filtro por cidade` |
| `fix` | Correção | `fix(galeria): corrige a ordem das fotos` |
| `docs` | Documentação | `docs: explica o cache` |
| `refactor` | Reorganização sem mudar o comportamento | `refactor(favoritos): simplifica o estado` |
| `perf` | Desempenho | `perf(imagens): reduz o tamanho do logo` |
| `test` | Testes | `test(filtros): cobre a busca vazia` |
| `chore` | Manutenção e pacotes | `chore(deps): atualiza o next` |
| `ci` | Verificações automáticas | `ci: roda os testes de ponta a ponta` |

Também são aceitos `style`, `build` e `revert`. O tipo define o número da [próxima versão](Publicação#versões).

## O que é verificado

| Verificação | Onde vale |
|---|---|
| Lint, Testes, Build e Auditoria de Segurança | `develop` e `main` |
| Preview do Vercel | `develop` e `main` |
| Conversas resolvidas | `develop` e `main` |
| Origem do PR | Só na `main` |

## Editar esta wiki

A wiki não passa por pull request: o que você salva aparece na hora. Quando uma mudança no código alterar algo descrito aqui, atualize a página logo após o merge.
