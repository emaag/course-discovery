# Development log

[Back to the README](../README.md)

## Development Log

<details>
<summary>Condensed build history — click to expand</summary>

### Scaffolding

Docker Compose (WordPress, MySQL, phpMyAdmin), plugin skeleton (PSR-4
under `OxfordInternational\CourseDiscovery\`), and a minimal companion
theme. WordPress installed, plugin/theme activated, ACF installed as the
one allowed external plugin.

### Domain layer

`Domain/ValueObject` (`PostId`, `Price`, `StartDate`, `Location`,
`CategoryTerm`) and `Domain/Model` (`Course`, `Instructor`, `Provider`),
with `Course::locations()` deriving and de-duplicating locations from
Providers rather than storing them independently. `course`/`instructor`/
`provider` post types and the hierarchical `course_category` taxonomy
registered behind filterable registrar interfaces
(`course_discovery_post_types`/`course_discovery_taxonomies`). ACF field
groups (`CourseFieldGroup`, `ProviderFieldGroup`) registered in code, not
left as UI-only config. `bin/seed.php` added as a repeatable, idempotent
dummy-data generator (tag-and-purge-before-reseed) rather than a shipped
SQL dump, so the same dataset reproduces on any environment.

### Query, filter pipeline, REST, frontend

`Filter\FilterCriteria` plus one class per filter (search, provider,
location, category, start date) behind a shared `Filter` interface,
composed by `FilterPipeline`. Categories push down into a real
`tax_query` (an indexed taxonomy join); Provider/Location/StartDate
filter as in-PHP predicates over hydrated `Course` objects, since ACF's
serialized storage for those fields isn't reliably `meta_query`-matchable
— matching against typed, already-parsed domain objects removes that
ambiguity. `CourseQueryBuilder` abstracts `WP_Query` entirely; a REST
layer (`GET /courses`, `GET /filters`) and a server-rendered,
progressively-enhanced frontend (`$_GET` → same filter pipeline → same
results the REST API returns, with `assets/js/frontend.js` only
replacing the full-page reload with a `fetch`) both consume it, so
there's one source of truth for "what matches." Native
`<details>`/checkbox disclosures for all four multi-selects, keyboard-
operable and JS-optional by construction.

Deployed to production (shared cPanel
hosting, no Docker) — same codebase, plugin/theme, and seeder.

### Testing infrastructure

A `WP_UnitTestCase` integration suite (`wp-phpunit` +
`yoast/phpunit-polyfills`, against the plugin's real WordPress install)
alongside the WordPress-independent unit suite, migrations/custom DB
tables (`MigrationRunner`, two denormalised lookup tables kept in sync by
`FilterIndexSync` on save/delete — not yet wired into the query builder,
documented as the scale-evolution path), and a Playwright e2e suite
(keyboard operability, combobox behaviour, filter narrowing).

**Real bugs this layer caught, not just inspection:** a "register once"
static guard on `CourseSearchClause`'s hooks silently broke under
`WP_UnitTestCase`'s hooks-table reset between tests (removed the guard —
`add_filter()` already dedupes); ACF's `update_field()` bypasses
`save_post_course` entirely, so the seeder's courses never reached the
lookup-table sync until a `wp_update_post()` call was added; getting a
real browser running in a constrained sandbox needed a manual
`libnspr4`/`libnss3` workaround, and `--single-process` Chromium flags
made `.click()` unreliable there specifically (confirmed as an
environment artifact, not a site bug, by swapping in
`.dispatchEvent('click')` as a diagnostic) — the committed specs use
idiomatic Playwright throughout regardless.

### Brief-compliance review

A deliberate line-by-line pass of the actual implementation against the
brief — not just re-reading prose — found and fixed three real issues:
two false claims that had crept into this README, **none of the five
named extensibility hook examples had a test actually proving a third
party could use them** (added `ExtensibilityHooksIntegrationTest`, a
real `add_filter()` against each), and **a real production bug** — the
`start_dates` ACF field had no format enforcement, so a typo (or any
non-admin-form write) would fatal-error every page listing courses.
Fixed with two layers: `acf/validate_value` rejects malformed input at
entry, and `Course::fromPost()` also catches and skips a malformed value
already in the database, logging why, rather than taking the whole site
down.

### Tooling, admin dashboard, accessibility rework

PHPStan (level 8, WordPress/ACF Pro stubs) added as a second static
gate, catching two real type gaps (`array_map()` silently losing
`list<>` shape without `array_values()`, and `CourseQueryBuilder`
assuming `WP_Query::$posts` is always `WP_Post[]`, not true once a third
party's `course_discovery_query_args` hook sets `fields => 'ids'`). The
wp-admin Courses list table gained Price/Providers/Locations/Start Dates
columns (reusing `Course::fromPost()`, so it can't drift from the REST
API/frontend), with a numeric, not lexical, price sort.

Locations and Start Dates (the two filters the brief specifically names
as needing a "dropdown combobox") were reworked from a plain `<details>`
disclosure into a real ARIA `role="combobox"`/`role="listbox"` widget —
arrow keys, Home/End, typeahead, `aria-activedescendant` tracking — as a
progressive JS enhancement over markup that still works with JavaScript
disabled. Providers/Categories deliberately kept as the plain
disclosure, since the brief only requires multi-select for those two.

### CI pipeline

Three jobs (`quality`: unit + PHPStan, pure PHP; `integration`: real
`WP_UnitTestCase` against a plain downloaded WordPress core + ACF zip, no
live install needed; `e2e`: the actual `docker-compose.yml` stack,
provisioned via WP-CLI, seeded, driven by Playwright). Pushed and
watched three real runs rather than trusting the YAML on inspection —
caught two genuine bugs this way: the `e2e` job wasn't running `composer
install` before starting the stack, so the bind-mounted `vendor/` didn't
exist and seeding fatal-errored; and a **real, previously-undiscovered
production bug** in `frontend.js` — its filter/pagination fetch built a
URL assuming `rest_url()` never carries its own query string, which is
false under WordPress's default "Plain" permalink structure (every
environment this suite had run against before had already changed away
from that default), silently 404ing every filtered request. Reproduced
on a disposable second Docker stack before fixing it with a proper
`URL`/`URLSearchParams` merge.

### Architecture polish

Closed two findings from a full architecture self-review: the archive
template ran two independent full course queries per page view (one for
results, one for filter options) even though they're identical whenever
no filter is selected — `FilterCriteria::isEmpty()` now lets the
template fetch once and derive both from it, only in that specific case.
Course cards (server-rendered PHP partial vs. client-rendered JS
template) never showed Providers/Instructors despite both already being
in the REST payload — added to both renderers, plus an e2e test
asserting the two field lists can't silently drift apart again.

### Production sync, SSL, and a security audit

Deployed the accumulated commits to production and removed a third
active plugin (`litespeed-cache`) found there — the brief requires no
external plugins besides ACF. Found HTTPS broken again: cPanel's
AutoSSL feature is disabled at the hosting-package level, and even a
prior support-assisted fix hadn't lasted. Fixed it durably with a
self-managed Let's Encrypt certificate (`acme.sh`, HTTP-01 webroot
validation, installed via a separate cPanel API unaffected by the
AutoSSL restriction) plus an automatic reload hook and renewal cron —
verified against the live site over real HTTPS with the actual
Playwright suite, not just curl. (`.dev` domains are hardcoded into
every major browser's HSTS-preload list, so a broken cert there means
the site is unreachable by any real visitor, not just "HTTPS down, HTTP
still works.")

A manual security audit — not part of the brief — of both the plugin
code and the live deployment's real-world exposure came back clean on
the plugin side (parameterised SQL throughout, consistent output
escaping, sanitised input, no `eval`/`exec`/`unserialize`, `composer
audit` clean), but found two real WordPress-core-default issues on the
live site: `GET /wp/v2/users` exposes every login username with no
authentication required, and the `generator` meta tag discloses the
exact WordPress version. Fixed both (`Security\CoreHardening`), verified
the fix doesn't overreach into blocking this plugin's own public
routes, and deployed to production the same way.

**Current totals:** 83 unit + 41 integration + 19 e2e tests, PHPStan
level 8 clean, three-job CI green on every push.

</details>
