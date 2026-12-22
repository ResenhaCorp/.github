# .github

Guidelines e workflows reutilizáveis da ResenhaCorp. Os padrões de teste e da esteira estão
no ADR 0075 do projeto.

## Workflows reutilizáveis

| Workflow | Jobs | Usado por |
| --- | --- | --- |
| `pr.yml` | Conferindo o título (Conventional Commits), Procurando segredos (gitleaks), Revisando dependências | todos |
| `go.yml` | Checando o código (golangci-lint), Compilando (`go build` e imagem Docker sem publicar), Testando (`go test -race` com cobertura) | backend |
| `pnpm.yml` | Checando o código (Biome, `typecheck`), Compilando (`build`), Testando (`test:coverage`) | frontend, mobile |
| `playwright.yml` | Procurando mudanças de tela, Testando as telas (Chromium e WebKit) | frontend |
| `terraform.yml` | Checando o código e a segurança (fmt, validate, tflint, trivy) | infra |
| `sonar.yml` | Analisando a qualidade (quality gate do SonarQube Cloud) | todos |
| `prints-playwright.yml` | Gera os prints de referência no Linux e entrega como artifact | frontend (etiqueta `atualizar-prints` no PR) |
| `deploy-compose.yml` | Imagem ARM no GHCR e deploy por SSH no Cloudflare Tunnel (`docker compose`) | backend |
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
| `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` | frontend |
| `EXPO_TOKEN` | mobile |

O backend precisa de `Dockerfile`, de `deploy/compose.yml`, com a imagem em `${IMAGEM}`, e de
`deploy/<ambiente>.vars`, com os valores do ambiente que não são segredo (ex.: a porta). O app
precisa de `eas.json` com o perfil `producao` e o canal `homologacao`.
