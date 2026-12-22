# Proposal

## Why

Azerbaijani-speaking users have no simple way in this product to check the weather in a city, in their own language and with their own spelling. This first change delivers the smallest useful version: type a city, see its weather now.

## What Changes

- Add a search page where a user types a city name and sees its current temperature in Celsius and the weather condition.
- Find cities typed with Azerbaijani letters (e.g. "Gəncə"), including those the weather source only knows under another spelling.
- When several cities share a name, pick the best match and show its country.
- Show place names in Azerbaijani when the weather source has them.
- Show a clear message when the city is not found, and an error with a retry button when the weather service is unavailable.
- Show all labels, messages and weather conditions in Azerbaijani.
- Add a backend HTTP endpoint for current weather by city name, described by a shared API contract.

Out of scope: forecast, geolocation, favourites, accounts, and choosing between several matching cities.

## Capabilities

### New Capabilities

- `current-weather`: looking up a city by name and showing its current weather, including city matching, language, and failure behaviour.

### Modified Capabilities

None.

## Impact

- **weather-spec**: new API contract file, the source of truth for both applications.
- **weather-backend**: currently empty; gains a Spring Boot application with one endpoint.
- **weather-frontend**: currently empty; gains a React + TypeScript application with one page.
- **External dependency**: Open-Meteo geocoding and forecast APIs. They need no API key, but the free tier is for non-commercial use and its data requires attribution.
