# Coding Standards – F1 TechTrack Project

Deze richtlijnen beschrijven hoe ik de code binnen het F1 TechTrack-project structureer en schrijf. Door hier consequent aan te houden blijft de code overzichtelijk, goed onderhoudbaar en makkelijk uit te breiden.

## Framework & Taal

### Svelte 5
Het project draait op Svelte 5 met de nieuwe Runes Mode. Dit betekent dat alle state en logica via runes wordt gedaan.


### TypeScript
Alles wordt geschreven in TypeScript met strikte types. Ik geef altijd expliciete types mee aan:
- Function parameters and return types
- Interface definitions
- State variables
- Component props

## Projectstructuur

### Directory Organization
The project follows a modular structure with clear separation of concerns:

```
src/
├── lib/
│   ├── config/        # API endpoints / instellingen
│   ├── types/         # TypeScript types
│   ├── utils/         # API-calls, helpers, datatransformatie
│   └── assets/        # Afbeeldingen en icons
├── routes/            # Pagina’s en views
└── completed/         # Herbruikbare componenten
```

### Bestandsnamen
- **Componenten**: PascalCase (e.g., `Timeline.svelte`, `Header.svelte`)
- **Utils**: camelCase (e.g., `api.ts`, `chart.ts`, `format.ts`)
- **Types**: camelCase (e.g., `f1.ts`)
- **Config**: camelCase (e.g., `api.ts`)

## Code-organisatie

### Imports
Imports worden gestructureerd van boven naar beneden:
1. Externe libraries (`import * as d3 from "d3"`)
2. Componenten
3. Types
4. Config
5. Utils
6. Assets

**Example:**
```typescript
import * as d3 from "d3";
import Timeline from "../completed/Timeline.svelte";
import Header from './header.svelte';

// Types
import type { Driver, RaceSession } from '$lib/types/f1';

// Config
import { API_ENDPOINTS } from '$lib/config/api';

// Utils
import { fetchRaceSessionsWithResults } from '$lib/utils/api';
import { formatDate } from '$lib/utils/format';

// Assets
import headerImage from '$lib/assets/header.jpg';
```

## API & Data

### API Calls

Alle API-functionaliteit staat in `lib/utils/api.ts`.
Elke functie heeft één taak, heeft duidelijke error-handling en geeft typed data terug.

### Datatransformatie

Logica voor grafieken en berekeningen staat los in lib/utils/chart.ts, zodat componenten schoon en leesbaar blijven.


## State & Effects

- $state() voor lokale state
- $derived() om data om te zetten voor grafieken
- $effect() voor API-calls en reacties op state-wijzigingen

Naamgeving

- Variabelen & functies → camelCase
- Types & componenten → PascalCase
- Constantes → UPPER_SNAKE_CASE

### Code-stijl

- 4 spaties indentatie
- Geen trailing whitespace
- Logische lege regels tussen secties
- Max ~100 karakters per regel
- Altijd puntkomma’s

## Foutafhandeling

API-fouten worden netjes opgevangen en gelogd. Waar nodig werk ik met fallback-waardes om crashes te voorkomen.

## Bronnen project

De afbeeldingen die gebruikt zijn voor dit project/wiki zijn of eigen foto's, foto's uit de API of foto's van de website van [Redbull.com](https://www.redbull.com/nl-nl/athlete/max-verstappen-bio).