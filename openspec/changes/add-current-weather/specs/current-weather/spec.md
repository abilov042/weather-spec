# Spec Delta

## Purpose

Lets a user look up a city by name and see its current weather in Azerbaijani, with clear feedback when the city or the weather data cannot be found.

## ADDED Requirements

### Requirement: Show current weather for a city
The system SHALL show the current temperature and weather condition of the city the user searched for. The temperature SHALL be in degrees Celsius, rounded to the nearest whole degree.

#### Scenario: City is found
- **WHEN** the user submits "Bakı"
- **THEN** the page shows the place name "Bakı", its country, the current temperature in °C and the weather condition

#### Scenario: Temperature rounds to zero from below
- **WHEN** the current temperature is -0.4 °C
- **THEN** the page shows "0 °C", not "-0 °C"

#### Scenario: Weather code is not recognised
- **WHEN** the weather source returns a condition code the system does not know
- **THEN** the page shows the temperature and the condition "Naməlum"

### Requirement: Validate the city name
The system SHALL accept a city name of 1 to 100 characters after trimming surrounding whitespace, and SHALL NOT look up a name outside those limits.

#### Scenario: Empty input
- **WHEN** the user submits an empty or whitespace-only name
- **THEN** the page shows "Şəhər adını daxil edin" and no lookup is made

#### Scenario: Surrounding whitespace
- **WHEN** the user submits "  Bakı  "
- **THEN** the result is the same as for "Bakı"

#### Scenario: Name is too long
- **WHEN** a client requests weather for a name longer than 100 characters
- **THEN** the request is rejected as invalid and no lookup is made

### Requirement: Find cities typed with Azerbaijani letters
The system SHALL find a city typed with Azerbaijani letters, regardless of letter case, including when the weather source lists it only under another spelling.

#### Scenario: Source knows the Azerbaijani spelling
- **WHEN** the user submits "Gəncə", "gəncə" or "GƏNCƏ"
- **THEN** the page shows the weather for Gəncə, Azerbaijan

#### Scenario: Source knows only another spelling
- **WHEN** the user submits "Lənkəran", "Ağcabədi" or "Yevlax"
- **THEN** the page shows the weather for that city in Azerbaijan

#### Scenario: City outside Azerbaijan
- **WHEN** the user submits "Təbriz"
- **THEN** the page shows the weather for Tabriz, Iran

### Requirement: Choose the best match for a shared name
When several places match, the system SHALL use one of them: a place in Azerbaijan whose name matches the typed name if there is one, otherwise the most relevant match. Only populated places SHALL be considered.

#### Scenario: Several cities share a name
- **WHEN** the user submits "London"
- **THEN** the page shows the weather for London in the United Kingdom, with the country name

#### Scenario: Azerbaijani city shares its name with a larger foreign place
- **WHEN** the user submits "Qax" or "Şuşa"
- **THEN** the page shows the weather for the city in Azerbaijan

#### Scenario: A non-city has the same name
- **WHEN** the only close match for a spelling is an airport or a mountain
- **THEN** that place is not used as the result

### Requirement: Show the country of the result
The system SHALL show the country of the matched city with every result, whenever the weather source provides it.

#### Scenario: Country is known
- **WHEN** weather is shown for Paris in France
- **THEN** the page shows "Fransa" with the city name

#### Scenario: Country is missing
- **WHEN** the weather source gives no country for the matched place
- **THEN** the page shows the result without a country and without an empty placeholder

### Requirement: Show place names in Azerbaijani
The system SHALL show city and country names in Azerbaijani when the weather source has them, and otherwise the name the source provides. A name known to be wrong in the source SHALL be corrected.

#### Scenario: Azerbaijani name exists
- **WHEN** the user submits "Baku"
- **THEN** the page shows "Bakı" and "Azərbaycan"

#### Scenario: Azerbaijani name does not exist
- **WHEN** the source has no Azerbaijani name for the matched city
- **THEN** the page shows the name the source provides

#### Scenario: Source labels Yevlax incorrectly
- **WHEN** the user submits "Yevlax"
- **THEN** the page shows "Yevlax", not "Gəncə"

### Requirement: Report a city that is not found
The system SHALL show a clear message when no place matches the name, distinct from the message for an unavailable service and without a retry button.

#### Scenario: Unknown city
- **WHEN** the user submits "Xyzqq"
- **THEN** the page shows "Şəhər tapılmadı. Adı yoxlayıb yenidən axtarın." and no retry button

### Requirement: Report an unavailable service with a retry
The system SHALL show an error with a retry button when weather cannot be loaded, whether the weather source or the system's own backend fails. Each lookup SHALL end in a result or an error within 15 seconds.

#### Scenario: Weather source fails
- **WHEN** the weather source returns an error, times out or returns unusable data
- **THEN** the page shows "Hava məlumatı hazırda əlçatan deyil." and a "Yenidən cəhd et" button

#### Scenario: Backend cannot be reached
- **WHEN** the page cannot reach the backend
- **THEN** the page shows the same error and retry button

#### Scenario: Retry
- **WHEN** the user presses "Yenidən cəhd et"
- **THEN** the system repeats the lookup for the last submitted city, even if the input text has since changed

### Requirement: Reflect only the latest search
The system SHALL show a loading state during a lookup and SHALL show only the outcome of the most recent search.

#### Scenario: Lookup in progress
- **WHEN** a lookup is running
- **THEN** the page shows "Yüklənir…" and no earlier result or error

#### Scenario: Earlier response arrives late
- **WHEN** the user searches "Bakı", then "Paris", and the response for "Bakı" arrives last
- **THEN** the page shows the weather for Paris

### Requirement: Use Azerbaijani throughout the interface
The system SHALL show every label, message and weather condition in Azerbaijani, and SHALL declare the page language as Azerbaijani.

#### Scenario: Weather condition
- **WHEN** the current weather is overcast
- **THEN** the page shows "Tutqun"

#### Scenario: Error text
- **WHEN** any error is shown
- **THEN** its text is in Azerbaijani and contains no technical or English text from the backend or weather source

### Requirement: Credit the weather source
The system SHALL show a visible credit linking to Open-Meteo.

#### Scenario: Credit is visible
- **WHEN** the page is open
- **THEN** it shows "Hava məlumatı: Open-Meteo.com" with a link to the source
