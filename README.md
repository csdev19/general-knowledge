# General Knowledge

Hub central de conocimiento reutilizable para construir productos: arquitectura,
stacks (web / api / mobile / desktop), manejo de errores, monorepos y packages.

La idea: **una sola fuente de verdad**. Los templates y proyectos nuevos **enlazan
aquí** en lugar de arrastrar copias de la documentación. Cuando eliges un stack,
ya está todo preparado — solo lo consumes.

## Cómo está organizado

Dos capas:

- **Conocimiento plano por tema** — la fuente de verdad, reutilizable y (en su mayoría)
  agnóstica del stack. Cada carpeta tiene su propio `README.md` índice.
- **[`stacks/`](./stacks/)** — recetas que **componen** los temas planos en una guía
  "cómo construir con este stack". No duplican contenido: enlazan + agregan las notas
  de ensamblaje propias de cada stack. **A esto apunta el README de un template.**

## Temas

| Tema                                 | Qué contiene                                                                                                                                                                                                                                                                                                                                                         |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [architecture/](./architecture/)     | DDD + hexagonal, bounded contexts, shared kernel, repository pattern, domain modeling, observabilidad, security hardening, ADRs                                                                                                                                                                                                                                      |
| [effect/](./effect/)                 | Effect as a default backend tool: why adopt it and when not to, adoption as a decision about **reach** (and the one capability that forces the boundary to move), the lazy-service pattern, and the traps — dishonest error channels, cached failures, runtime ownership, guards that pass for the wrong reason                                                      |
| [error-handling/](./error-handling/) | Result types, response helpers, api-response-types, error handlers, retrospectiva de centralización                                                                                                                                                                                                                                                                  |
| [web/](./web/)                       | TanStack Start/Router/Query, data loading, server functions, UI package compartido, bundle splitting, **Core Web Vitals: cómo medir con honestidad** (nunca desde el dev server, Lighthouse sobre un script propio, las dos correcciones que necesita una medición local, y el baseline append-only)                                                                                                                                                                                                                                                                 |
| [api/](./api/)                       | Hono + oRPC en Cloudflare Workers, patrón api-contract, cliente isomórfico, ADR, gotchas de auth, **servicio de auth centralizado** (topología cross-origin: la tríada CORS/`trustedOrigins`/cookies, KV como caché de sesión)                                                                                                                                       |
| [auth/](./auth/) | Better Auth playbooks across server, web and Electron: **upgrade 1.4 → 1.7** (breaking changes, contract test), **Google sign-in** (linking policy and the pre-hijack guard, consent screen, legal pages, secrets), **desktop sign-in through the browser** (deep link + PKCE + paste-code fallback, one single-instance lock) and **web email flows** (verification by link, neutral errors, post-sign-in landing) |
| [convex/](./convex/)                 | Convex como backend reactivo: conexión del cliente (las dos URLs, `useQuery` reactivo, API generada en monorepo) y **Better Auth hosteado dentro de Convex** (versiones SDK 57, fix del `useSession` colgado, `expo-network`, overrides, `exp://`); **webhooks externos sin polling** (escribir solo si cambió, firma, sin reintentos de GitHub, desarrollo local)                                                                                                                   |
| [mobile/](./mobile/)                 | Expo / React Native: estructura + domain compartido, **dev builds & Metro** (cuándo recompilar, conexión emulador), **build & install** (debug/release × perfil, `run:*` vs EAS, un install por ambiente, dónde viajan realmente las env vars, **+ kit copy-paste con los scripts completos**) y **Google Maps** (dev build, key, Maps SDK Android + billing, SHA-1) |
| [desktop/](./desktop/)               | Electron, Tauri and native Swift. Electron: main/renderer/preload, IPC tipado, permisos nativos, vault local-first, media pipeline, **dependencias nativas (rebuild explícito, nunca `postinstall`)**, **speech-to-text local (sidecars obligatorios, la compuerta de voz no es portable entre motores, disciplina de benchmark con hashes de modelo)**, distribución. Tauri: webview vs Rust core placement of business logic. Swift: DDD layering as SwiftPM targets, React/TypeScript → SwiftUI equivalences, and the AppKit lifecycle under SwiftUI (the composition root builds, the app delegate acts). **Native Swift: DDD layering as SwiftPM targets**                                                                                                                                                                                    |
| [distribution/](./distribution/)     | Shipping a desktop app outside the store: the sign → notarize → staple → DMG → feed → publish spine, the app icon and DMG install window (the `.DS_Store` trick, the black-label trap, and the Electron `dmg:` recipe with tray and dev Dock icons), and per-toolchain challenges — **Swift/Xcode + Sparkle** and **Electron + electron-updater** written from shipped apps                                                                                          |
| [infra/](./infra/)                   | Domains, DNS, and Cloudflare edge routing; **[a fixed dev tunnel](./infra/fixed-dev-tunnel-for-devices.md)** so a phone reaches the local API at one URL (one-level hostname, token auth through `.env`, rotate by command); **[deploy environments](./infra/deploy-environments.md)** (what a tier costs, where it goes in the branch flow, Previews vs Wrangler environments, and the Service-Binding-by-name trap); the standalone **[Infisical playbook](./infra/infisical-secrets.md)** with risk-based folders, consumer tags, Worker/build/signing boundaries, and explicit CI migration status; the **[README and variable-inventory contract](./infra/environment-inventory.md)**; and the separate optional Varlock and Alchemy evaluations.        |
| [monorepos/](./monorepos/)           | Turborepo + Bun workspaces, CI/CD por proyecto, PR checks, **costo de runners (macOS ×10, escalera per-PR → merge → nightly → release)**, **ciclo de vida de la caché de Actions (tope de 10 GB, limpieza al cerrar un PR)**, release-please, estrategia de testing, **secrets de Workers dentro del deploy (`--secrets-file`)**, **protección de `production` en un repo público** |
| [packages/](./packages/)             | Convención `infra-*`, build strategy (src vs dist), repository contracts, caso de estudio de un package                                                                                                                                                                                                                                                              |
| [product/](./product/)               | Product marketing: evidence-first positioning, outcome ladders, claim governance, page arguments, visual proof, CTAs, and validation                                                                                                                                                                                                                                  |
| [design/](./design/)                 | The owner's personal taste profile for UI an agent builds on his personal projects: principles (calm by default, the words rule, tokens source of truth), a never list, a reference bank of links plus notes, and one page per app type (landing, dashboard, CLI, mobile, desktop, playful tools). Owner-specific; grows only by confirmed write-back |
| [verification/](./verification/)     | Recetas para **capturar evidencia** por superficie (web con Playwright, HTTP/CLI como texto, Electron, mobile, desktop nativo, embedded/M5Stack), con estado `probed`/`unprobed` que los agentes actualizan |
| [conventions/](./conventions/)       | Constants/enums-as-const, schemas-first, **backlog and roadmap** (issues as backlog, promise-only roadmap, derived status), **design workflow** (capture → design → spec + ADR PR → ephemeral plan → ship) and **ADR pattern**, **feature docs as memory** (flat file per feature, generated index), **delegación a agentes**, **tool doctor** (chequea, nunca instala), **CI/CD: un gate `verify` local (lefthook) + tiers**, handoffs verificables, **evidence-driven optimization** (evidencia → presupuesto → optimización), **conventions behind each agent skill** (briefings, audit briefs, cross-machine sessions, test audits) |

## Stacks (recetas listas)

Ver **[stacks/](./stacks/)** para las guías de ensamblaje:

| Stack                                                      | Caso de uso                                                                       |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [fullstack-hono-orpc](./stacks/fullstack-hono-orpc.md)     | Web + API type-safe (Hono + oRPC) en Cloudflare Workers. **Default.**             |
| [fullstack-elysia-eden](./stacks/fullstack-elysia-eden.md) | Web + API type-safe (Elysia + Eden Treaty)                                        |
| [fullstack-convex](./stacks/fullstack-convex.md)           | Fullstack reactivo con Convex (realtime)                                          |
| [service-only-hono](./stacks/service-only-hono.md)         | Servicio backend sin cliente, compartido por varios productos (auth centralizado) |
| [mobile-expo](./stacks/mobile-expo.md)                     | App móvil Expo sobre el domain + API compartidos                                  |
| [desktop-electron](./stacks/desktop-electron.md)           | App de escritorio Electron local-first                                            |
| [desktop-tauri](./stacks/desktop-tauri.md)                 | Lightweight local-first Tauri desktop app                                         |
| [desktop-swift](./stacks/desktop-swift.md)                 | Native macOS app in SwiftUI (menu bar), from `swift-desktop-template`             |

## Cómo lo usa un template / proyecto

1. El `README` del proyecto enlaza al stack elegido: `stacks/<stack>.md`.
2. La receta lo lleva, en orden, por los docs de conocimiento plano que necesita.
3. Nada de copiar y pegar docs entre proyectos — se enlaza a este hub.

## Convenciones que vale la pena adoptar desde el día 1

- **[Backlog and roadmap](./conventions/backlog-and-roadmap.md)** — el backlog es la lista de
  GitHub Issues con label `backlog`; el roadmap por producto es solo la promesa (fase + link al
  issue), editado al prometer, nunca al shippear; el estado siempre se deriva.
- **[Patrón changelog](./conventions/changelog-pattern.md)** — diario de decisiones en el
  docs app: un archivo por entrada, índice auto-generado (cero merge conflicts),
  complementa el `CHANGELOG.md` de release-please.
- **[Design workflow](./conventions/design-workflow.md)** — idea capturada → diseño (research,
  chequeo contra ADRs existentes, opciones en prosa, hard gate) → spec + ADRs en su propio PR →
  plan efímero en la rama de código, borrado al shippear.
- **[ADR pattern](./conventions/adr-pattern.md)** — formato de una ADR (contexto, decisión,
  alternativas, consecuencias, no-objetivos, condición de reapertura) y cuándo hace falta una.
- **[Feature docs as memory](./conventions/feature-docs-as-memory.md)** — un archivo plano por
  feature (transversal a capas), índice generado, tabla de paths como contrato, `lastVerified`.
- **[Plan → backlog](./conventions/plan-to-backlog.md)** — convertir un plan aprobado en
  entregables autosuficientes del backlog, ejecutables por agentes en paralelo.
- **[Delegación a agentes](./conventions/ai-agent-delegation.md)** — los dos modos
  (rápido/caro vs lento/barato), qué roles nunca se abaratan, y la evidencia medida de
  que lo que hace lento un trabajo delegado es la estructura del proceso, no el tier
  del modelo.

---

_El diseño de este hub está en [`docs/specs/2026-07-10-general-knowledge-hub-design.md`](./docs/specs/2026-07-10-general-knowledge-hub-design.md)._

## Product legal documents

- [Terms, privacy, Cloud and cookies templates](./legal/README.md) — reusable starting points for evolving products, with adaptation guidance.
- [Software licensing](./legal/software-licensing.md) — picking a license for a source-published tool: permissive, copyleft, non-commercial or competing-use, plus relicensing, CLA and trademark mechanics.
