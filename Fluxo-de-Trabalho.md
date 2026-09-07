# Fluxo de Trabalho

Resumo do processo de contribuição do dia a dia. Guias completos e mais detalhados vivem em `docs/FLUXO_DE_TRABALHO.md` e `docs/CONTRIBUTING.md` dentro do repositório — esta página é a referência rápida.

## Estrutura de branches

```
feature/* ───┐
fix/*     ───┼──► developer ──► main (produção)
hotfix/*  ───┘
              (1 aprovação)    (2 aprovações)
```

- Nunca se faz push direto em `main` ou `developer` (ambas protegidas — ver [[CI CD e Deploy]]).
- Todo trabalho acontece em uma branch própria, criada a partir de `developer` atualizada.
- PRs de `feature/*`/`fix/*`/`hotfix/*` vão **sempre** para `developer`, nunca direto para `main`.
- Só `developer` pode abrir PR para `main`.

### Nomenclatura de branches

| Tipo de trabalho | Prefixo | Exemplo |
| --- | --- | --- |
| Nova funcionalidade | `feature/` | `feature/adicionar-filtro-cidade` |
| Correção de bug | `fix/` | `fix/corrigir-paginacao` |
| Correção urgente em produção | `hotfix/` | `hotfix/corrigir-crash-login` |

## Passo a passo

1. **Atualize `developer`:**
   ```bash
   git checkout developer
   git pull origin developer
   ```
2. **Crie sua branch:**
   ```bash
   git checkout -b feature/nome-descritivo-da-tarefa
   ```
3. **Desenvolva** (`pnpm dev`, rotas em `src/app/`, componentes em `src/componentes/`, serviços em `src/services/`).
4. **Verifique antes de commitar:**
   ```bash
   pnpm lint
   pnpm test:run
   ```
5. **Commit no padrão Conventional Commits** (ver seção abaixo).
6. **Mantenha atualizado com `developer`** (rebase, para manter histórico limpo):
   ```bash
   git pull origin developer --rebase
   ```
7. **Push e abra o PR** para `developer`:
   ```bash
   git push -u origin feature/nome-da-tarefa
   # ou: gh pr create --base developer --title "..." --body "..."
   ```
8. **Aguarde o CI** (lint, testes, build) e **1 aprovação** de revisão.
9. **Merge**, delete a branch remota, e localmente:
   ```bash
   git checkout developer
   git pull origin developer
   git branch -d feature/nome-da-tarefa
   ```

Para produção: PR de `developer → main`, exige CI verde + **2 aprovações**. Após o merge, `release.yml` cuida da versão automaticamente (ver [[CI CD e Deploy]]).

## Conventional Commits (obrigatório)

Formato: `tipo(escopo): descrição curta`

| Tipo | Quando usar |
| --- | --- |
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Apenas documentação |
| `style` | Formatação (não altera lógica) |
| `refactor` | Refatoração sem mudar comportamento |
| `perf` | Melhoria de performance |
| `test` | Adicionar/corrigir testes |
| `build` | Alterações no build/dependências |
| `ci` | Alterações no CI/CD |
| `chore` | Tarefas gerais |
| `revert` | Reverter commit anterior |

Regras: tipo e descrição em minúsculas, sem ponto final, máximo 72 caracteres no subject e 100 no header total. Validado automaticamente pelo `commitlint` no hook `commit-msg`.

```bash
# Certo
git commit -m "feat(eventos): adiciona filtro por cidade"
git commit -m "fix(admin): corrige validação de formulário"

# Errado
git commit -m "Adicionei feature"        # sem tipo
git commit -m "FEAT: nova feature"       # maiúsculas
git commit -m "feat: adiciona filtro."   # ponto final
```

## O que acontece automaticamente no commit (Husky)

1. **`lint-staged`** — roda ESLint + Prettier só nos arquivos modificados.
2. **`commitlint`** — valida a mensagem do commit.

Se algo falhar, o commit é bloqueado — corrija (`pnpm lint:fix && pnpm format`), re-adicione os arquivos e tente de novo.

## Regras importantes

**Sempre:**
- Criar branch a partir de `developer` atualizada
- Seguir Conventional Commits
- Rodar lint e testes antes do push
- Abrir PR para `developer` (nunca direto para `main`)
- Manter a branch atualizada com `developer`

**Nunca:**
- Push direto em `main` ou `developer`
- PR de feature diretamente para `main`
- Merge com CI falhando ou sem as aprovações necessárias
- Commitar o arquivo `.env.local`
- Usar `console.log` no código (use `console.warn`/`console.error`)

## Modelo de descrição de PR

```markdown
## O que foi feito
- ...

## Como testar
1. ...

## Screenshots (se aplicável)
[¢W imagens aqui]
```

Veja também: [[CI CD e Deploy]], [[Setup Local]], [[Troubleshooting]].
