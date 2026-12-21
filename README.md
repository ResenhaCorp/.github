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
