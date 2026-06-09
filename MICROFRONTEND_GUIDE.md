# Microfrontend Guide

## Purpose

This file is intended as a reusable baseline for ELK microfrontends. It describes the common code style, architecture habits, and the basic rules for working with `@elk-ui/kit`.

Primary UI library docs:
- https://elk-ui-kit.studiotg.ru/?path=/docs/%D0%B3%D0%BB%D0%B0%D0%B2%D0%BD%D0%B0%D1%8F--docs

## Stack Baseline

- React 18
- TypeScript with `strict: true`
- Effector for state and side effects
- SCSS modules for local styles
- `@elk-ui/kit` for UI components
- `@elk-ui/shadow-dom-utilities` for Shadow DOM integration
- Webpack + Module Federation

## Project Structure

Use layer-based structure:

- `src/app` — app bootstrap, providers, routing
- `src/pages` — route-level pages
- `src/widgets` — large UI blocks assembled from features/entities/shared
- `src/features` — business interactions and view-model logic
- `src/entities` — domain models, api, mappers, entity UI
- `src/shared` — constants, helpers, ui primitives, utils, api client

Recommended rule:
- business logic goes to `features`/`entities`
- route composition goes to `pages`
- reusable low-level helpers go to `shared`
- widgets should mostly compose existing logic, not invent new domain state

## Imports

Prefer aliases from `tsconfig.json`:

```ts
import Routing from '@app/routing';
import {Payment} from '@widgets/payment';
import {Toast} from '@shared/utils';
import {PaymentListElem} from '@entities/payment';
```

Import order:

1. React and external libs
2. internal aliases (`@app`, `@pages`, `@widgets`, `@features`, `@entities`, `@shared`)
3. local relative imports
4. styles last

Example:

```ts
import React from 'react';
import {useUnit} from 'effector-react';
import {Button, Typography} from '@elk-ui/kit';
import {SomeModel} from '@features/someFeature';
import {formatCurrency} from '@shared/utils';
import styles from './component.module.scss';
```

## React Style

- use function components
- keep props typed explicitly
- destructure props in the function signature when it improves readability
- small pure helpers may live near the component
- avoid heavy business logic directly in JSX
- move repeated mapping or branching into named helpers
- keep render trees flat when possible

Preferred:

```tsx
type CardProps = {
  title: string;
  onClick?: () => void;
};

export const Card = ({title, onClick}: CardProps) => {
  return <Button onClick={onClick}>{title}</Button>;
};
```

## Effector Style

- create a dedicated domain per feature/entity
- keep events, effects, stores, and `sample` blocks grouped
- side effects go through effects, not directly from components
- components should mostly read stores and trigger events
- use gates for page/widget lifecycle when needed

Preferred shape:

```ts
const featureDomain = rootDomain.createDomain('featureDomain');

const FeatureGate = createGate({name: 'FeatureGate', domain: featureDomain});
const loadFx = featureDomain.createEffect({name: 'loadFx', handler: loadData});
const filterChanged = featureDomain.createEvent<string>();
const $items = featureDomain.createStore<Item[]>([]);

sample({
  clock: FeatureGate.open,
  target: loadFx,
});
```

## API, DTO, Mapper

- keep raw API types in `api/dto.ts`
- keep transport logic in `api/api.ts`
- keep response normalization in `api/mappers.ts`
- UI/components should consume mapped frontend types, not raw DTO shape
- if backend can return `null`, reflect that in DTO types explicitly

Recommended split:

- `api.ts` — request/response transport
- `dto.ts` — backend contract
- `mappers.ts` — backend to frontend mapping
- `types.ts` — frontend model types

## Naming

- components: `PascalCase`
- hooks, utils, events, stores: `camelCase`
- store names start with `$`
- effect names end with `Fx`
- SCSS module files use `*.module.scss`
- prefer explicit names like `paymentCheckboxChanged`, `mappedTaxLandResponse`

## Styling

- local component styles go to SCSS modules
- use ELK design tokens and CSS variables instead of hardcoded colors
- prefer `var(--elk-...)` tokens
- avoid styling library internals unless there is no safer public API
- if overriding library internals is unavoidable, document why in code review or nearby comment

Preferred:

```scss
.title {
  color: var(--elk-text-primary);
  margin-bottom: var(--elk-spacing-s);
}
```

Avoid:

```scss
.title {
  color: #25272d;
  margin-bottom: 10px;
}
```

### Design Tokens

Source docs:

- color palette: https://elk-ui-kit.studiotg.ru/?path=/docs/%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B8%D0%B7%D0%B0%D0%B9%D0%BD-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B-%D1%86%D0%B2%D0%B5%D1%82%D0%BE%D0%B2%D0%B0%D1%8F-%D0%BF%D0%B0%D0%BB%D0%B8%D1%82%D1%80%D0%B0--docs
- spacing system: https://elk-ui-kit.studiotg.ru/?path=/docs/%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B8%D0%B7%D0%B0%D0%B9%D0%BD-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BE%D1%82%D1%81%D1%82%D1%83%D0%BF%D0%BE%D0%B2--docs
- border radius system: https://elk-ui-kit.studiotg.ru/?path=/docs/%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B8%D0%B7%D0%B0%D0%B9%D0%BD-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D1%81%D0%BA%D1%80%D1%83%D0%B3%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-%D1%83%D0%B3%D0%BB%D0%BE%D0%B2-%D0%B3%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D1%8B--docs

Use tokens from these systems directly instead of inventing local values.

Examples:

```scss
.card {
  background: var(--elk-surface-tertiary);
  color: var(--elk-text-primary);
  border-radius: var(--elk-border-radius-3xl);
  padding: var(--elk-spacing-l);
}

.secondaryText {
  color: var(--elk-text-secondary);
}

.successText {
  color: var(--elk-accent-success);
}
```

Preferred token groups:

- colors: `--elk-text-*`, `--elk-surface-*`, `--elk-outline-*`, `--elk-accent-*`, `--elk-faint-*`
- spacing: `--elk-spacing-*`, `--elk-mobile-spacing-*`
- radii: `--elk-border-radius-*`

Do not:

- hardcode colors like `#25272d`, `#fff`, `#e2e4e9` if there is an ELK token
- hardcode spacing like `10px`, `18px`, `22px` if a spacing token fits
- create one-off border-radius values when a standard ELK radius is enough

## UI-lib: `@elk-ui/kit`

Use `@elk-ui/kit` as the default source for base UI controls and layout pieces.

Common imports:

```ts
import {Button, Checkbox, ContentBlock, Input, Label, Spinner, Switch, Tooltip, Typography} from '@elk-ui/kit';
```

Icons are imported separately:

```ts
import {Search} from '@elk-ui/kit/lib/icons';
```

Shadow DOM wrapper:

```tsx
import {ElkShadowWrapper} from '@elk-ui/shadow-dom-utilities';

export const App = () => {
  return (
    <ElkShadowWrapper>
      <Routing />
    </ElkShadowWrapper>
  );
};
```

### Import Rules

- prefer top-level imports from `@elk-ui/kit`
- do not deep-import internal component files from the library
- deep import is acceptable for icons only if that pattern is already used in the project
- prefer library props and design tokens before custom wrappers or CSS hacks

### Typical UI-kit Examples

Typography:

```tsx
import {Typography} from '@elk-ui/kit';

<Typography weight='medium' color='var(--elk-text-primary)'>
  Заголовок
</Typography>
```

Button:

```tsx
import {Button} from '@elk-ui/kit';

<Button size='l' variant='primary' onClick={handleClick}>
  Продолжить
</Button>
```

Content block:

```tsx
import {ContentBlock} from '@elk-ui/kit';

<ContentBlock hasBorder={false}>
  <div>Контент</div>
</ContentBlock>
```

Checkbox:

```tsx
import {Checkbox} from '@elk-ui/kit';

<Checkbox
  checked={checked}
  size='l'
  onChange={(e) => setChecked(e.currentTarget.checked)}
/>;
```

Input with icon:

```tsx
import {Input} from '@elk-ui/kit';
import {Search} from '@elk-ui/kit/lib/icons';

<Input
  value={value}
  onChange={(e) => setValue(e.target.value)}
  leftIcon={<Search size={20} color='var(--elk-outline-tertiary)' />}
  placeholder='Поиск'
/>;
```

Toast container:

```tsx
import {ToastContainer, useToast} from '@elk-ui/kit';
```

### UI-lib Notes

- `Typography`, `Button`, `Input`, `Checkbox`, `Switch`, `ContentBlock`, `Label`, `Tooltip`, `Drawer`, `Accordion`, `Spinner` are common first-choice building blocks
- if a component already exists in UI-kit, prefer it over a custom base implementation
- if custom behavior is needed, compose around UI-kit components first
- be careful with CSS overrides of internal classes like `.elk-base-checkbox__input` or `.elk-base-checkbox__icon`

## Microfrontend-Specific Notes

- keep public widget API small and explicit
- avoid leaking backend DTOs across module boundaries
- isolate configuration and remote integration near the app boundary
- prefer stable exported entry points for widgets/features
- when using Module Federation, avoid assumptions about the host app's global styles and routing behavior

## Short Review Checklist

- types are strict and reflect nullable backend fields
- component uses aliases and local module styles
- business logic is not hidden inside JSX
- Effector logic is in model/store layer, not inside the page
- UI uses `@elk-ui/kit` first, custom CSS second
- CSS uses ELK tokens
- public behavior is safe inside Shadow DOM and host shell
