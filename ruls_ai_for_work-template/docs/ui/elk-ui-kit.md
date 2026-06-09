# ELK UI Kit

Primary docs:
- https://elk-ui-kit.studiotg.ru/?path=/docs/%D0%B3%D0%BB%D0%B0%D0%B2%D0%BD%D0%B0%D1%8F--docs

## Rule

Use `@elk-ui/kit` as the default source for base UI components.

## Common Imports

```ts
import {
  Accordion,
  Button,
  Checkbox,
  ContentBlock,
  Drawer,
  Input,
  Label,
  Spinner,
  Switch,
  Tooltip,
  Typography,
} from '@elk-ui/kit';
```

Icons:

```ts
import {Search} from '@elk-ui/kit/lib/icons';
```

Shadow DOM wrapper:

```tsx
import {ElkShadowWrapper} from '@elk-ui/shadow-dom-utilities';
```

## Import Policy

- prefer top-level imports from `@elk-ui/kit`
- do not deep-import internal component implementations
- use icon imports the same way as existing ELK projects
- prefer kit props and kit tokens before CSS hacks

## Examples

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

## Notes

- prefer kit components over custom base controls
- be careful with overrides of internal classes like checkbox internals
- if a kit component is enough, do not recreate it locally
