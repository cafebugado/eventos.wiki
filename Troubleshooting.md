# Troubleshooting

Soluções para os problemas mais comuns. Versão resumida e atualizada de `docs/TROUBLESHOOTING.md`.

## Instalação

### `pnpm: command not found`

```bash
npm install -g pnpm
# ou
corepack enable
corepack prepare pnpm@latest --activate
```
Feche e reabra o terminal depois.

### `ERR_PNPM_FROZEN_LOCKFILE`

O lockfile está desatualizado em relação ao `package.json`.

```bash
pnpm install --no-frozen-lockfile
```

### Versão do Node muito antiga

```bash
node --version
# precisa ser 20.x ou superior
```

## Rodando o projeto

### Tela branca / "Erro ao carregar" nas listagens

Se aparecer mesmo com o `.env.local` configurado corretamente, **não é** um problema do seu ambiente local — verifique primeiro se a API pública de produção (`https://v3.api.eventoscafebugado.cafebugado.com.br`) está no ar. O app depende inteiramente dela; sem resposta da API, as páginas de listagem mostram o estado de erro por design (ver [[Arquitetura]] — tratamento de erro em camadas).

```bash
ls .env.local
cp .env.example .env.local   # se não existir
```

Depois de editar `.env.local`, reinicie o servidor (`Ctrl+C` e `pnpm dev` de novo).

### Porta 3000 já em uso

```bash
# Linux/Mac
lsof -i :3000
kill -9 <PID>

# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```
Ou rode em outra porta: `pnpm dev -- -p 3001`.

### Hot reload não funciona

```bash
rm -rf .next
pnpm dev
```

## Git

### Commit rejeitado pelo lint (pre-commit hook)

```bash
pnpm lint
pnpm lint:fix
pnpm format
git add .
git commit -m "feat(escopo): descricao"
```

### Commit rejeitado pelo commitlint

A mensagem não segue Conventional Commits (ver [[Fluxo de Trabalho]]). Exemplos corretos:

```bash
git commit -m "feat(eventos): adiciona filtro por cidade"
git commit -m "fix(admin): corrige validacao de formulario"
git commit -m "docs: atualiza guia de contribuicao"
```

### Conflitos no rebase

```bash
git status                       # ver arquivos em conflito
# resolva manualmente (<<<<<<<, =======, >>>>>>>)
git add arquivo-resolvido.jsx
git rebase --continue
# ou, para desistir: git rebase --abort
```

### `fatal: not a git repository`

Você não está na pasta do projeto: `cd eventos`.

## Testes

### Erro de import/module nos testes

```bash
pnpm test:run   # limpa e roda de novo
```

### Testes E2E falhando

```bash
npx playwright install   # primeira vez
pnpm dev                  # em um terminal
pnpm test:e2e             # em outro
```

### Cobertura abaixo do mínimo

O projeto exige 55% de linhas / 50% de funções / 48% de branches (ver [[Testes e Qualidade]]).

```bash
pnpm test:coverage   # relatório detalhado mostra o que falta cobrir
```

## CI/CD (GitHub Actions)

| Erro no CI | Solução |
| --- | --- |
| Lint falhou | `pnpm lint:fix && pnpm format` |
| Testes falharam | `pnpm test:run` e corrija |
| Build falhou | `pnpm build` localmente e corrija |
| "Branch origin invalid" | Confira se o PR é para `developer` vindo de `feature/*`/`fix/*`/`hotfix/*`, ou para `main` vindo de `developer` (ver [[Fluxo de Trabalho]]) |

PR não pode ser mergeado? Verifique: CI verde, aprovações suficientes (1 para `developer`, 2 para `main`), conversas resolvidas, branch atualizada com a base:

```bash
git pull origin developer --rebase
git push --force-with-lease
```

## Comandos úteis de emergência

```bash
git checkout -- nome-do-arquivo.jsx   # desfazer alterações em um arquivo
git checkout -- .                      # desfazer tudo que não foi commitado
git reset --soft HEAD~1                # desfazer o último commit (mantendo as alterações)
git log --oneline -20                  # histórico de commits
git diff developer                     # diferença entre sua branch e developer
```

## Não encontrou a solução?

1. Procure o erro no histórico de Issues do GitHub.
2. Pergunte no canal da equipe.
3. Abra uma Issue com: sistema operacional, versão do Node (`node --version`), mensagem de erro completa e passos para reproduzir.

Veja também: [[Setup Local]], [[Fluxo de Trabalho]], [[CI CD e Deploy]].
