# Internationalization

The store ships in **English** and **Persian (فارسی)**. The globe button in the header switches language, and the choice is remembered.

- Dictionaries: `src/i18n/en.ts`, `src/i18n/fa.ts`
- `t(key, params)` for UI strings, `L({ en, fa })` for catalog text
- `money()`, `num()` and `time()` format with `Intl` (`fa-IR` gives Persian digits)
- RTL: `<html dir="rtl">` plus CSS logical properties (`inset-inline-start`, `margin-inline-end`), so layouts mirror without separate styles

## Adding a language

1. Add the code to the `Locale` type in `src/core/types.ts`
2. Create `src/i18n/<code>.ts` with the same keys as `en.ts`
3. Register it in `src/i18n/index.ts`
4. Add the language to every `LText` in `src/data/menu.ts`
