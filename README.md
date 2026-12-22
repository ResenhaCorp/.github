# .github

Guidelines e workflows reutilizáveis da ResenhaCorp. Os padrões de teste e da esteira estão
no ADR 0075 do projeto.

## Workflows reutilizáveis

| Workflow | Jobs | Usado por |
| --- | --- | --- |
| `go.yml` | Lint (golangci-lint), Build (`go build` e imagem Docker sem publicar), Testes (`go test -race` com cobertura) | backend |
| `pnpm.yml` | Lint e tipos (Biome, `typecheck`), Build (`build`), Testes (`test:coverage`) | frontend, mobile |
| `playwright.yml` | Mexe em tela?, Telas (Chromium e WebKit) | frontend |
| `terraform.yml` | Lint e segurança (fmt, validate, tflint, trivy) | infra |
| `sonar.yml` | Quality gate do SonarQube Cloud | todos |
| `deploy-compose.yml` | Imagem ARM no GHCR e deploy por SSH no Cloudflare Tunnel (`docker compose`) | backend (produção) |
| `deploy-railway.yml` | `railway up` a partir do `Dockerfile` | backend (homologação, até a VM da Oracle) |
| `deploy-pages.yml` | Build e publicação no Cloudflare Pages | frontend (web e painel) |
| `deploy-eas.yml` | EAS Update em homologação, EAS Build em produção | mobile |

Cada repositório chama os seus em `.github/workflows/ci.yml`:

```yaml
jobs:
  go:
    name: Go
    uses: ResenhaCorp/.github/.github/workflows/go.yml@main
```

## O que cada projeto precisa ter

- **Go:** `go.mod` na raiz; o `Dockerfile`, quando houver, também.
- **pnpm:** `package.json` e `pnpm-lock.yaml` na raiz, Biome como dependência e, em cada
  pacote, os scripts `typecheck` (`tsc --noEmit`), `build` (no app, `expo export`) e `test:coverage` (gera
  `coverage/lcov.info`).
- **Playwright:** `playwright.config.ts` na raiz, com os testes em `e2e/`.
- **Terraform:** arquivos `.tf`; o `.tflint.hcl` fica na raiz.
- **SonarQube:** o segredo `SONAR_TOKEN` na organização.

Enquanto o repositório não tem o arquivo do projeto, o job avisa e passa.

## Deploy (ADR 0077)

Merge na `develop` publica em `homologacao`; tag `v*` num commit da `main` publica em
`producao`, com aprovação no ambiente.

Segredos em cada ambiente do GitHub:

| Segredo | Usado por |
| --- | --- |
| `DEPLOY_SSH_HOST`, `DEPLOY_SSH_USER`, `DEPLOY_SSH_KEY`, `DEPLOY_SSH_KNOWN_HOSTS` | backend |
| `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET` (token de serviço do Cloudflare Access) | backend |
| `APP_*`: cada um vira o arquivo `secrets/<nome em minúsculo>` do Compose | backend |
| `RAILWAY_TOKEN` (token do projeto, do ambiente de homologação) | backend |
| `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` | frontend |
| `EXPO_TOKEN` | mobile |

O backend precisa de `Dockerfile` e `deploy/compose.yml`, com a imagem em `${IMAGEM}`. No Railway, as
variáveis do app e o Postgres ficam no próprio projeto, não no GitHub. O app
precisa de `eas.json` com o perfil `producao` e o canal `homologacao`.
