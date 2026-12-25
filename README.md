# clojure_base_template

My own default Clojure/ClojureScript template for building new projects.

## Included Libraries

- [`cljs-components`](https://github.com/davidpham87/cljs-components):
  4-layer Reagent/Re-frame UI primitives with open skins (`:unstyled`,
  `:semantic-css`, `:tailwind-md3`).
- [`cljs-worker`](https://github.com/davidpham87/cljs-worker):
  Decomplected Web Worker protocol, browser shell, `serve-worker!`,
  opt-in `core.async` channels, and Re-frame effects.
  - Optimization guide: https://davidpham87.github.io/cljs-worker/

Both are pinned in `deps.edn` under `:deps` so their pure `.cljc`
namespaces work in JVM tests and their `.cljs` namespaces work under
`:cljs` / `:shadow-cljs`.

## Commands

```bash
clojure -X:test                     # Run JVM tests
npm install                         # Install JS dependencies
clojure -M:shadow-cljs compile app  # Compile browser bundle
```
