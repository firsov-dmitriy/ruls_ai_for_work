# Microfrontends Code Style

## Scope

This file is the shared baseline for ELK microfrontends.

## Stack

- React 18
- TypeScript with strict typing
- Effector
- SCSS modules
- `@elk-ui/kit`
- Module Federation

## Layers

- `app` — bootstrap, providers, routing
- `pages` — route screens
- `widgets` — assembled large UI blocks
- `features` — business interactions and state orchestration
- `entities` — domain models, API, mapping, entity UI
- `shared` — generic utilities, constants, base UI helpers

## Imports

Use aliases and keep styles last.

```ts
import React from 'react';
import {useUnit} from 'effector-react';
import {Button, Typography} from '@elk-ui/kit';
import {SomeModel} from '@features/someFeature';
import {formatCurrency} from '@shared/utils';
import styles from './component.module.scss';
```

Recommended import order:

1. React and external packages
2. internal aliases
3. local relative imports
4. styles

## React Rules

- prefer function components
- type props explicitly
- keep JSX readable
- move non-trivial branching into helpers
- avoid mixing transport/business logic directly into page JSX

## Effector Rules

- create a domain per feature/entity
- keep effects, events, stores, and `sample` blocks grouped
- do side effects in effects
- components read stores and trigger events
- use gates for lifecycle-driven loading

## API Rules

- raw contracts in `api/dto.ts`
- requests in `api/api.ts`
- normalization in `api/mappers.ts`
- frontend model types in `types.ts`
- nullability from backend must be reflected in DTO types

## Naming

- components: `PascalCase`
- variables/functions/events: `camelCase`
- stores start with `$`
- effects end with `Fx`
- SCSS files: `*.module.scss`

## Styling Rules

- use ELK tokens via `var(--elk-...)`
- avoid hardcoded colors, spacing, border radius where token exists
- avoid library-internal CSS overrides unless necessary

## Review Checklist

- types match backend reality
- aliases are used consistently
- UI uses `@elk-ui/kit` first
- business logic stays out of dumb presentational components
- styles use design tokens
