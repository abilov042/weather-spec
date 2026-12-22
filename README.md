# weather-spec

Specifications and the API contract shared by `weather-backend` and `weather-frontend`.

- `openspec/`: requirements, designs and task lists, managed with OpenSpec
- `contracts/weather-api.yaml`: the HTTP API contract (OpenAPI 3.0.3)

## API contract

`contracts/weather-api.yaml` is the source of truth. Change it here first, then update both applications:

- **weather-backend** keeps a copy in its test resources and checks its responses against it.
- **weather-frontend** generates its API types from it and commits the generated file.

Check the contract, including its examples, from the root of this repository (rules are in `redocly.yaml`):

```
npx @redocly/cli@2.98.0 lint contracts/weather-api.yaml
```
