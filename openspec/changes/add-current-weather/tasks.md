# Tasks

Group 1 is done in `weather-spec`, group 2 in `weather-backend`, group 3 in `weather-frontend`. Groups 2 and 3 depend only on group 1 and can run in parallel. Task 3.7 needs both.

## 1. Contract

- [x] 1.1 Write `contracts/weather-api.yaml` (OpenAPI) with the endpoint, `city` limits, response fields, condition enum and error codes from design decisions 2 and 3; verify an OpenAPI linter reports no errors
- [x] 1.2 Add examples for 200 (including a null `country`), 400, 404 and 503; verify the linter validates them against their schemas
- [x] 1.3 Document in the `weather-spec` README where the contract lives and how each application uses it; verify the paths named there exist

## 2. Backend

- [ ] 2.1 Create the Spring Boot project with Gradle and Java 25 and describe build and run in the README; verify `./gradlew build` passes and the application starts
- [ ] 2.2 Implement the name helpers (Azerbaijani lowercasing, fallback spelling, comparison key); verify unit tests cover every mapped letter, `I`/`İ`, NFD input and "Ağcabədi"/"Ağcabedi"
- [ ] 2.3 Implement the Open-Meteo geocoding and forecast clients with configurable base URLs and the 4-second total limit per call; verify WireMock tests cover success, no results, UTF-8 encoding of "Gəncə", 429, 5xx, a timeout, a slowly dripping body and malformed data
- [ ] 2.4 Implement city matching and the name correction map (design decision 4); verify tests with recorded responses for Gəncə, Lənkəran, Ağcabədi, Yevlax, Şuşa, Qax, Təbriz, Baku, London, Paris, Moskva and an unknown name
- [ ] 2.5 Implement the WMO code mapping; verify a parameterised test covers every code in the design table and an unknown code
- [ ] 2.6 Implement `GET /api/v1/weather/current` with trimming, length validation and problem responses; verify MVC tests cover 200, 400 (missing, blank, 101 characters), 404 and 503, and that 400 makes no Open-Meteo call
- [ ] 2.7 Copy the contract into test resources and check endpoint responses against it; verify the test fails when a response field is renamed

## 3. Frontend

- [ ] 3.1 Create the Vite React + TypeScript project with Vitest, Testing Library, MSW and the `/api` dev proxy, set `lang="az"` and an Azerbaijani page title, and describe build and run in the README; verify build, lint and a smoke test pass
- [ ] 3.2 Generate and commit API types from the contract with a documented script; verify rerunning the script produces no diff
- [ ] 3.3 Add one file with all Azerbaijani texts, including a text for every condition; verify type checking fails if a condition has no text
- [ ] 3.4 Implement the API client with the 15-second limit and outcomes by `code`; verify tests cover success, 404 with and without `CITY_NOT_FOUND`, 503, a non-JSON error, a network failure and a timeout
- [ ] 3.5 Implement the search form and result view with rounding, optional country and the Open-Meteo credit; verify tests cover blank input, a 100-character limit, -0.4 °C, a null country and the credit link
- [ ] 3.6 Implement the loading, not-found and unavailable states with retry; verify tests cover retry after the input changed, a late response from an earlier search, and that messages are announced to screen readers
- [ ] 3.7 Run both applications together against live Open-Meteo; verify Gəncə, Lənkəran, Yevlax, London and "Xyzqq" behave as specified, and that stopping the backend shows the error and that retry works after restarting it
