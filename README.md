# .github

Deployed to Azure by the infra repository.

| Branch | Environment |
|---|---|
| `dev` | dev |
| `qa` | qa |
| `test` | test |
| `main` | prod |

Push to a branch and the `deploy` workflow asks the infra repository to deploy that commit; the result shows up as a commit status `azure/<env>`.
Names and sizes live in [`.azure-app.yml`](.azure-app.yml). Missing Azure resources are created on first deploy.
