## Gekozen API


De APi die ik uiteindelijk gekozen heb is die van [OPEN F1](https://openf1.org/), een open-source databron die uitgebreide Formule 1-gegevens beschikbaar stelt, zoals sessies, coureurs en uitslagen. Omdat de API niet wordt uitgebracht door Formula 1 zelf, is de betrouwbaarheid afhankelijk van de community die het project onderhoudt. Dit betekent dat er geen officiële uptimegaranties zijn, maar door de transparante documentatie en actieve bijdragers is de API in de praktijk stabiel en goed bruikbaar voor analyse-toepassingen. De dataset wordt continu aangevuld op basis van publieke timing feeds, waardoor nieuwe races meestal snel na afloop beschikbaar zijn.

In de code wordt de data opgehaald via verschillende endpoints, waarbij elke request eerst gecontroleerd wordt op een geldige response en op het juiste formaat. Voor het efficiënt verwerken van race-informatie haal ik alle beschikbare sessies op en combineer deze met één grote dataset van alle sessieresultaten. Door vervolgens lokaal te filteren op session_key ontstaat een snelle manier om complete races inclusief hun resultaten te construeren, zonder voor elke race een aparte API-call te hoeven doen. Deze verzamelde gegevens worden daarna gebruikt in de Svelte-applicatie, onder andere om met D3.js een dynamisch lijndiagram te genereren.


```js
export const API_ENDPOINTS = {
    sessions: 'https://api.openf1.org/v1/sessions?year=2025&session_name=Race',
    sessionResult: 'https://api.openf1.org/v1/session_result', // All session results (filter by session_key)
    sessionResultByKey: 'https://api.openf1.org/v1/session_result?session_key=', // Single session (fallback)
    drivers: 'https://api.openf1.org/v1/drivers?session_key=9869'
} as const;
```

```js
/**
 * Fetch all race sessions
 */
export async function fetchRaceSessions(): Promise<RaceSession[]> {
    const response = await fetch(API_ENDPOINTS.sessions);
    if (!response.ok) {
        throw new Error(`Sessions request failed (${response.status})`);
    }

    const sessions = await response.json();
    if (!Array.isArray(sessions)) {
        throw new Error('Unexpected sessions response format');
    }

    return sessions;
}
```