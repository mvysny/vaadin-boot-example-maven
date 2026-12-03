# Vaadin running in Embedded Jetty using Maven — AGENTS.md

## What this is

A demo project showing the possibility of running a Vaadin app from an
embedded Jetty, as a simple `main()` method. Uses [Vaadin Boot](https://github.com/mvysny/vaadin-boot). Requires Java 21+.

Both the development and production modes are supported. Also, the project
demoes packaging itself as a zip file containing a list of jars and a runner
script.

## Promises

- **A plain `main()`, no Spring.** Vaadin Boot starts embedded Jetty from `Main`: no Spring or Spring Boot, no WAR, no external servlet container.
- **Dev and production modes both run.** `exec:java` with live reload, and the packaged zip/tar.gz (plus the Docker image built from it) start as shipped.
- **A skeleton to copy.** Only the classes and dependencies needed to show both modes, the packaging and a browserless test; anything more belongs in the app built from it.

## Design docs

| File | Owns | Loaded |
|---|---|---|
| `README.md` | the pitch, the sibling projects, the live demo | — |
| `AGENTS.md` (this) | promises, invariants, the module map, conventions, commands | every turn |
| doc comments | what one symbol does and why it is shaped so | at the symbol |

Every fact lives in exactly one of these; the others link to it.

## Invariants

- **`src/main/resources/webapp/ROOT` stays on the classpath.** Vaadin Boot finds the web root through that resource and refuses to start without it.
- **Every test class runs `Bootstrap` itself:** `contextInitialized` in `@BeforeAll`, `contextDestroyed` in `@AfterAll`. MockVaadin fires no `@WebListener`, so a test that skips this runs without the app's initialization.
- **Views live under `com.vaadin.starter.skeleton`.** The tests' `Routes().autoDiscoverViews` scans only that package, so a view outside it is missing from every test.
- **`src/main/frontend/generated/` belongs to the Vaadin Maven plugin.** Every build regenerates it, so a hand edit is lost.

## Module map

- `src/main/java/com/vaadin/starter/skeleton/` — the whole app in one package: the entry point `Main`, `AppShell` for app-wide config (`@PWA`, stylesheets), `Bootstrap` for one-time init/teardown, and the `@Route` views.
- `src/main/resources/webapp/` — the webapp root: `styles.css`, the `ROOT` marker.
- `src/main/resources/META-INF/resources/icons/icon.png` — the PWA icon, outside `webapp/` because the production build looks for it on the classpath only (Vaadin Boot README, "PWA icon").
- `src/main/frontend/` — the Vite-managed frontend.
- `src/test/java/com/vaadin/starter/skeleton/` — the Karibu-Testing tests.
- `src/main/assembly/zip.xml`, `src/main/scripts/app` — production packaging: `target/*.zip` and `target/*.tar.gz`, each holding `lib/` (every runtime jar except `vaadin-dev`) and the `bin/app` launcher.
- `Procfile`, `system.properties`, `.env` — what a Heroku buildpack reads, v-herd.app's included ([Shepherd's guide](https://mvysny.github.io/shepherd-traefik/user/prepare-your-repo.html)): `.env` copies the runtime jars, Vaadin's development tooling excluded, into `target/dependency/`, and the `Procfile` starts `Main` on them and the project's jar.
- `Dockerfile` — a multi-stage build that runs `package` and then the unpacked tarball on `eclipse-temurin:21`.

## Conventions

- **Stack: Vaadin Flow in Java, Lumo theme, embedded Jetty through Vaadin Boot.**
- **`vaadin.version` drives both the BOM and `vaadin-maven-plugin`.** `vaadin-boot` and `karibu-testing-v24` are versioned separately from Vaadin, so check both for a matching release on every Vaadin bump.
- **Tests: Karibu-Testing with JUnit Jupiter, browserless.** Discover routes once per class in `@BeforeAll`, wrap each test in `MockVaadin.setup(routes)` / `tearDown()`, drive the UI with `_get` / `_setValue` / `_click`, and assert with `expectNotifications`.
- **A green `./mvnw test` doesn't prove the app starts.** Karibu never boots Jetty or Vaadin Boot, so after a dependency, resource or packaging change, start the app with `exec:java` and from the production zip.
- **Logging: SLF4J through `slf4j-simple`.** Levels are set in `src/main/resources/simplelogger.properties`.

## Commands

- `./mvnw test && design/verify_design_tripwires.sh` — the tests, then the doc-layer checks; run both before calling a change done.
- `./mvnw test -Dtest=MainViewTest#testGreeting` — one test.
- `./mvnw -C exec:java` — dev mode (Vite live reload) at <http://localhost:8080>; press Enter in the console to stop.
- `./mvnw -C clean package` — the release build (no profile: `build-frontend` always runs): optimized frontend bundle, `target/*.zip` and `target/*.tar.gz`.
- `unzip target/*.zip -d dist && dist/bin/app` — run the production artifact.
- `docker build -t test/vaadin-boot-example-maven:latest .` then `docker run --rm -ti -p8080:8080 -m256m test/vaadin-boot-example-maven` — the Docker image.
- CI (`.github/workflows/maven.yml`, on push and pull request): `./mvnw -C -B -e -V clean install` on JDK 21 and 25, plus `design/verify_design_tripwires.sh` in a job of its own.

## Skills this project follows

- **Component-oriented:** self-sufficient components that reach services or the DB directly, no MVC layers; the `cop` skill has the rules.
- **Browserless tests:** the MockVaadin lifecycle, lookups and Grid/ComboBox helpers; the `karibu-testing` skill.
- **Vaadin Boot apps:** adding views, services, styles, tests and persistence to an app started from `main()`; the `vaadin-boot-app` skill.

## Maintenance of this file

Loaded every turn; cap 34 KB. Over it, in this order:
delete what has no home — status, history, class lists, what the code already says; trim
each line to its fact plus one clause and send the explanation home — why →
`design/decisions.md`, how across symbols → `design/architecture.md`, how in one symbol →
its doc comment, what upstream does → `design/research.md`; only then a module's own
`AGENTS.md`, peripheral modules first, never the core. Never paraphrase a lazy entry into a
line here. `design/verify_design_tripwires.sh` checks the cap and the cites.
