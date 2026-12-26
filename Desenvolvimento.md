## Requisitos

- [Node.js](https://nodejs.org/) 22
- [pnpm](https://pnpm.io/installation) 10 ou superior

## Preparar o ambiente

```bash
git clone https://github.com/Comunidade-Cafe-Bugado/eventos.git
cd eventos
pnpm install
pnpm dev
```

Abra http://localhost:3000. O `pnpm install` também ativa as verificações feitas a cada commit.

## Variáveis de ambiente

Todas são opcionais. Para mudar alguma, rode `cp .env.example .env.local`.

| Variável | Para que serve | Se omitida |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | Endereço da API de eventos | Usa a API de produção, somente leitura |
| `NEXT_PUBLIC_SITE_URL` | Endereço do site em links e metadados | `https://eventos.cafebugado.com.br` |
| `NEXT_PUBLIC_SENTRY_DSN` | Registro de erros | O Sentry fica desligado |

Tudo que começa com `NEXT_PUBLIC_` fica visível no site. **Nunca use esse prefixo em uma chave secreta**, nem envie o `.env.local` para o GitHub.

## Comandos

| Comando | O que faz |
|---|---|
| `pnpm dev` | Inicia o servidor de desenvolvimento |
| `pnpm build` | Gera a versão de produção |
| `pnpm start` | Abre localmente a versão gerada |
| `pnpm lint` e `pnpm lint:fix` | Verifica e corrige o código com o ESLint |
| `pnpm format` e `pnpm format:check` | Formata e confere a formatação |
| `pnpm storybook` | Abre o catálogo de componentes |

Os comandos de teste estão em [Testes](Testes).

## Antes de abrir um pull request

1. Rode `pnpm lint`, `pnpm format:check`, `pnpm test:run` e `pnpm build`.
2. Confira os temas claro e escuro.
3. Confira no tamanho de celular.

## Dependências

Use sempre `pnpm add`, e envie o `pnpm-lock.yaml` junto com o `package.json`. O Dependabot abre pull requests de atualização para a `develop`.
