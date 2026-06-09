# Design Tokens

Source docs:

- palette: https://elk-ui-kit.studiotg.ru/?path=/docs/%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B8%D0%B7%D0%B0%D0%B9%D0%BD-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B-%D1%86%D0%B2%D0%B5%D1%82%D0%BE%D0%B2%D0%B0%D1%8F-%D0%BF%D0%B0%D0%BB%D0%B8%D1%82%D1%80%D0%B0--docs
- spacing: https://elk-ui-kit.studiotg.ru/?path=/docs/%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B8%D0%B7%D0%B0%D0%B9%D0%BD-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D0%BE%D1%82%D1%81%D1%82%D1%83%D0%BF%D0%BE%D0%B2--docs
- border radius: https://elk-ui-kit.studiotg.ru/?path=/docs/%D0%BF%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B8%D0%B7%D0%B0%D0%B9%D0%BD-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B0-%D1%81%D0%BA%D1%80%D1%83%D0%B3%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-%D1%83%D0%B3%D0%BB%D0%BE%D0%B2-%D0%B3%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D1%8B--docs

## Rule

Use ELK tokens directly instead of inventing local values.

## Preferred Token Groups

- colors: `--elk-text-*`, `--elk-surface-*`, `--elk-outline-*`, `--elk-accent-*`, `--elk-faint-*`
- spacing: `--elk-spacing-*`, `--elk-mobile-spacing-*`
- radius: `--elk-border-radius-*`

## Example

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

## Do Not

- do not hardcode colors when token exists
- do not hardcode spacing like `10px`, `18px`, `22px` when token fits
- do not invent one-off radius values if standard ELK radius is enough
