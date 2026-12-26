| Problema | O que fazer |
|---|---|
| `pnpm: command not found` | [Instale o pnpm](https://pnpm.io/installation) e reabra o terminal |
| `ERR_PNPM_OUTDATED_LOCKFILE` | Rode `pnpm install --no-frozen-lockfile` e envie o `pnpm-lock.yaml` |
| Os eventos não carregam | Confira se a [API](https://v3.api.eventoscafebugado.cafebugado.com.br/docs) responde e se `NEXT_PUBLIC_API_BASE_URL` está correta |
| Uma mudança no `.env.local` não aparece | Reinicie o `pnpm dev` |
| A porta 3000 está em uso | Rode `pnpm dev -p 3001` |
| A tela mostra código antigo | Pare o servidor, apague a pasta `.next` e rode `pnpm dev` |
| Uma chamada é bloqueada pelo navegador | Inclua o endereço em `connect-src`, no `next.config.mjs` |

## Commit recusado

- **Erro de código ou formatação:** rode `pnpm lint:fix` e `pnpm format`, e refaça o commit.
- **Erro na mensagem:** siga o [formato dos commits](Contribuição#mensagens-de-commit).

## Verificação falhando no pull request

| Verificação | O que fazer |
|---|---|
| Lint | `pnpm lint:fix` e `pnpm format` |
| Testes | `pnpm test:coverage` e corrija o que falhar |
| Build | `pnpm build` e corrija o erro |
| Origem do PR | Mude o destino do pull request para a `develop` |

## Atualizar sua branch

```bash
git fetch origin
git merge origin/develop
```

Se houver conflito, resolva os arquivos, use `git add` e termine com `git commit`.

Não resolveu? Abra uma [issue](https://github.com/Comunidade-Cafe-Bugado/eventos/issues) com a mensagem de erro, a versão do Node.js e os passos para repetir.
