# Como contribuir

Vale para todos os repositórios da ResenhaCorp: `backend`, `frontend`, `mobile` e `infra`.

## Fluxo

1. Pegue um card no [Kanban](https://github.com/orgs/ResenhaCorp/projects/4) e mova para
   **Fazendo**.
2. Crie uma branch curta a partir da `develop`, com o tipo e um resumo:
   `feat/palpite-pontos`, `fix/media-notas`.
3. Abra o PR para a `develop`, com `Closes #<número>` na descrição. O card vai para
   **Em revisão**.
4. Com os checks verdes e a aprovação, faça o merge por **squash**: o título do PR vira o
   commit na `develop`. O card vai para **Na develop**.
5. A `develop` sobe para a `main` por um PR de promoção, com **merge commit** (squash
   separaria as duas branches). Os cards vão para **Feito**. Uma tag na `main` faz o deploy em
   produção.

Ninguém faz push direto na `develop` nem na `main`.

## Commits e títulos de PR

Conventional Commits, em português e no infinitivo:

```
feat(palpite): calcular pontos do placar exato
fix(notas): arredondar a média em décimos
```

Tipos aceitos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `build`, `perf`,
`style`, `revert`. O check **PR / Conferindo o título** confere o título.

## Revisão

- Todo PR precisa de **1 aprovação** de outra pessoa.
- PR que mexe em `datasets/` ou `modelo/`, ou que muda um `esperado.json`, precisa de
  **2 aprovações** e da label `datasets`.
- Agente de IA não aprova PR, nem o próprio nem o dos outros.

## Testes

| Stack | Unitário | Tela |
| --- | --- | --- |
| Go | `testing` + `testify/require`, ao lado do código | — |
| Web e painel | Vitest, em `__tests__/` | Playwright, em `e2e/` |
| App | Jest com `jest-expo`, em `__tests__/` | Conferida no emulador ou simulador, com prints no PR |

- O nome do teste vem em português e descreve a regra:
  `it('calcula 3 pontos quando acerta o placar')`.
- O SonarQube exige 80% de cobertura no código novo.
- O print de referência do Playwright é gerado só no CI.

## Antes de abrir o PR

1. Rode o `check` do repositório, que faz o mesmo que o CI: `pnpm check` no `frontend` e no
   `mobile`, `make check` no `backend`.
2. Mudou tela? No `frontend`, rode também os testes de tela (`pnpm exec playwright test`). No
   `mobile`, confira no emulador ou simulador. Ponha no PR os prints de antes e depois, no
   desktop e no celular.
3. O lefthook roda sozinho: formatação e gitleaks no commit, padrão da mensagem no commit e o
   `check` inteiro no push. Não desligue nem pule os hooks.

## Checks obrigatórios

Os checks seguem o padrão `Grupo / ação`: `PR / Conferindo o título`, `PR / Procurando segredos`,
`PR / Revisando dependências`, `Checando o código`, `Compilando` e `Testando` da stack, e
`Sonar / Analisando a qualidade`. No `frontend` também roda o Playwright, quando o PR mexe em tela. O PR deve ficar
verde em até 10 minutos.

## Segredos

Nenhum valor secreto entra em repositório. Segredo vai no GitHub Actions ou no AWS Secrets
Manager. A varredura bloqueia o push que tiver um.
