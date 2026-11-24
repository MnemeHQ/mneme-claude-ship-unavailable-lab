# Architecture (synthetic)

This lab application has three packages:

- `src/app`: entry point and settings.
- `src/web`: request routing.
- `src/payments`: a public API module and private internals.

This fixture repository deliberately has no decision memory, so the
`mneme trusted gate` check cannot evaluate changes here.
