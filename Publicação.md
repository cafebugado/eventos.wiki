O site é hospedado no Vercel. Todo merge na `main` publica em [eventos.cafebugado.com.br](https://eventos.cafebugado.com.br).

## Publicar uma versão

1. Confira se as verificações da `develop` estão passando.
2. Abra um pull request da `develop` para a `main`, com a lista do que vai entrar.
3. Consiga as 2 aprovações.
4. Faça o merge com **Create a merge commit**.
5. Abra o site e confira a lista, um evento e as páginas que mudaram.

**Não use squash na `main`.** As duas branches ficariam com históricos diferentes, e os próximos pull requests teriam conflitos.

## Versões

Depois do merge, o GitHub cria a tag e a [versão](https://github.com/Comunidade-Cafe-Bugado/eventos/releases) com a lista de mudanças. Os commits definem o número:

| Commits | Exemplo |
|---|---|
| Algum com `!` antes dos dois-pontos, como `feat!:` | 1.4.2 para 2.0.0 |
| Algum `feat` | 1.4.2 para 1.5.0 |
| Os demais | 1.4.2 para 1.4.3 |

A versão oficial é a da tag. O campo `version` do `package.json` não é atualizado.

## Correção urgente

O caminho é o mesmo: corrija em uma branch `fix` criada da `develop` e publique. Se a `develop` tiver algo que ainda não pode ir ao ar, desfaça a publicação enquanto prepara a correção.

## Desfazer uma publicação

1. No Vercel, abra o projeto e use **Instant Rollback** para voltar ao deploy de produção que funcionava.
2. Corrija o problema na `develop`, abra o pull request para a `main` e faça o merge.
3. Depois da reversão, o Vercel deixa de colocar novas versões no ar sozinho. Promova o novo deploy com **Promote to Production** para voltar ao normal.

## Automação

| Workflow | Quando roda | O que faz |
|---|---|---|
| `ci.yml` | Pull requests, `main` e `develop` | Lint, testes, build e auditoria |
| `origem-pr.yml` | Pull requests para a `main` | Confere se a origem é a `develop` |
| `codeql.yml` | Pull requests, `main`, `develop` e toda segunda | Procura falhas de segurança no código |
| `pr-labeler.yml` | Pull requests | Aplica etiquetas e confere a descrição |
| `release.yml` | `main` | Cria a tag e a versão |

Os erros em produção aparecem no Sentry; visitas e desempenho, no painel do Vercel.
