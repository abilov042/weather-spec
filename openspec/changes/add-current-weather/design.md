# Design

## Context

See proposal.md for motivation and specs/current-weather/spec.md for requirements. `weather-backend` and `weather-frontend` contain only a README and a pointer to this spec store, so both applications start from scratch.

Open-Meteo needs two calls: geocoding (name → coordinates) and forecast (coordinates → weather). Live checks on 2026-12-22 showed:

- `language=az` returns Azerbaijani names, falling back to another name when none exists.
- Unknown names return HTTP 200 with no `results` field, not an error.
- Results include airports and mountains. "Lənkəran" returns only its airport; "Lankaran" returns the city.
- The first result is not always right: "Şuşa" → Sousse, Tunisia; "Qax" → Aba, Nigeria; "Ağcabədi" → Ajdabiya, Libya.
- "Yevlax" returns nothing. "Yevlakh" returns the right city (id 584649), wrongly labelled "Gəncə" in Azerbaijani.

## Goals / Non-Goals

**Goals:**
- City matching that is deterministic and testable without network access.
- One contract that both applications are tested against.

**Non-Goals:**
- Caching, rate limiting, a database, deployment and CI.
- An own gazetteer or full table of Azerbaijani names for foreign cities.

## Decisions

### 1. The frontend calls only our backend
The backend makes both Open-Meteo calls and returns one combined answer. Calling Open-Meteo from the browser would be less code, but would put matching rules in the UI and tie it to the provider's format.

### 2. Contract-first with OpenAPI
`contracts/weather-api.yaml` in `weather-spec` is the source of truth. The frontend generates its types from it; the backend checks its responses against a copy in its test resources. Generating the spec from backend code was rejected because the frontend would have to wait for the backend.

`GET /api/v1/weather/current?city={name}`

| Status | Body |
|---|---|
| 200 | `city` (string), `country` (string or null), `temperatureC` (number, unrounded), `condition` (enum) |
| 400 | problem with `code: INVALID_CITY` |
| 404 | problem with `code: CITY_NOT_FOUND` |
| 503 | problem with `code: WEATHER_UNAVAILABLE` |

Errors use `application/problem+json` plus `code`. The frontend decides by `code` and never displays `title` or `detail`. A 404 without `CITY_NOT_FOUND`, or any other unexpected response, is treated as unavailable, so a wrong URL never looks like a missing city.

### 3. The backend returns condition codes; the frontend owns the text
All Azerbaijani UI text stays in one frontend file. WMO codes map as follows:

| WMO codes | `condition` | Text |
|---|---|---|
| 0 | `CLEAR` | Aydın |
| 1 | `MAINLY_CLEAR` | Əsasən aydın |
| 2 | `PARTLY_CLOUDY` | Qismən buludlu |
| 3 | `OVERCAST` | Tutqun |
| 45, 48 | `FOG` | Duman |
| 51, 53, 55 | `DRIZZLE` | Çiskin |
| 56, 57 | `FREEZING_DRIZZLE` | Donan çiskin |
| 61, 63, 65 | `RAIN` | Yağış |
| 66, 67 | `FREEZING_RAIN` | Donan yağış |
| 71, 73, 75, 77 | `SNOW` | Qar |
| 80, 81, 82 | `RAIN_SHOWERS` | Leysan yağışı |
| 85, 86 | `SNOW_SHOWERS` | Güclü qar |
| 95 | `THUNDERSTORM` | Tufan |
| 96, 99 | `THUNDERSTORM_HAIL` | Dolu ilə tufan |
| other | `UNKNOWN` | Naməlum |

### 4. City matching
Geocoding uses `language=az&count=10`. Only results whose `feature_code` starts with `PPL` are kept.

Two helper forms of a name, both starting from NFC text lowercased with Azerbaijani rules (`I`→`ı`, `İ`→`i`):

- **Fallback spelling**, used as a second query: ə→a, ı→i, ş→sh, ç→ch, ğ→gh, ö→o, ü→u, c→j, x→kh, q→g.
- **Comparison key**, used only to compare names: the fallback spelling, then diacritics removed, e→a, and non-letters removed. "Ağcabədi" and "Ağcabedi" get the same key.

Steps, stopping at the first hit:

1. Query the typed name. Use the most populous Azerbaijan result with the same key.
2. If the typed name has none of the letters ə ı ş ç ğ ö ü or their capitals Ə İ Ş Ç Ğ Ö Ü, and there are results, use the first one. A plain `I` does not count, otherwise "VIENNA" would be matched differently from "Vienna".
3. Query the fallback spelling if it differs. Use the most populous Azerbaijan result with the same key.
4. Across both queries, use the most populous result from any country with the same key.
5. Use the first result of the first query, then of the second.
6. Otherwise the city is not found.

Alternatives checked against live data:
- *Always take the first result*: gives the wrong country for the cities listed in Context.
- *Always prefer an exact name match*: breaks foreign cities. "Moskva" becomes a village of 17 people and "Baku" a place in Congo.
- *Replace ə with e or a only*: does not find Lənkəran, Ağcabədi and Yevlax reliably.

A small id → name map corrects wrong source labels. It starts with one entry, `584649` → "Yevlax".

### 5. Failures and time limits
Timeouts, connection errors, non-2xx responses (including 429) and missing or malformed fields from Open-Meteo all become `WEATHER_UNAVAILABLE`. Only a valid response with no usable results counts as not found.

At most three calls run in sequence, each limited to 4 seconds in total, so the backend answers in about 12 seconds. The frontend gives up at 15 seconds. The backend does not retry on its own; the user has a retry button.

### 6. Stack
- **Backend**: current stable Spring Boot, Java 25, Gradle, `RestClient`; WireMock for Open-Meteo in tests. WebFlux adds nothing for sequential calls.
- **Frontend**: Vite, React, TypeScript, Vitest, Testing Library and MSW. Plain component state with `AbortController` is enough for one request; no data-fetching or i18n library.
- The Vite dev server proxies `/api` to the backend, so no CORS setup is needed. Production is assumed to serve both from one origin.

## Risks / Trade-offs

- [Azerbaijani names of some foreign cities are matched wrongly: "Vaşinqton" → a place in Argentina, "Nyu-York" → a place in Ukraine, "Roma" → a place in Romania] → The country is always shown, so the mismatch is visible. An alias table can be added later.
- [An Azerbaijani village could win over a better-known foreign city with the same name] → Did not happen for the major cities checked; tests cover London and Paris.
- [Open-Meteo data or ranking may change] → Tests use recorded responses; matching rules sit in one class.
- [Free tier is non-commercial and rate limited] → Limits appear as the unavailable error. Commercial use needs a paid plan.
