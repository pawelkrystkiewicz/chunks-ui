---
"chunks-ui": patch
---

Changed: `Menu.RadioGroup` now takes its type from the installed `@base-ui/react`. With Base UI 1.10 it is generic, so `onValueChange` receives the type of `value`; with 1.9 it is typed as before. `MenuRadioGroupProps` keeps `value` as `any` on both.
