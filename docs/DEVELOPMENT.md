# Development

[Back to the README](../README.md)

## Environment Requirements

| Requirement | Version | Notes |
|--------------|---------|-------|
| Docker & Docker Compose | — | Only host-side dependency needed to run the stack. |
| WordPress | 7.0.2 | Pinned via the `wordpress:7.0.2-php8.2-apache` image in `docker-compose.yml`. |
| PHP | 8.2+ | Matches the pinned image tag and the plugin's `composer.json` (`"php": ">=8.2"`). WordPress 7.0 recommends PHP 8.3+, but 8.2 is still supported and is what the plugin targets. |
| MySQL | 8.0 | Provisioned by the `db` service. |
| Composer | 2.x | Only needed on the host, to install plugin dependencies and run tests (`wp-content/plugins/course-discovery/`) — not required inside the container. |

**WordPress 7.0.2 is a security release** (17 July 2026), patching a
critical pre-authentication RCE chain (dubbed "wp2shell": CVE-2026-63030,
a route-confusion issue in WordPress core's built-in REST batch endpoint
chained into a SQL injection in `WP_Query`'s `author__not_in` parameter,
CVE-2026-60137). This plugin's own REST endpoints aren't exposed to that
specific vector regardless of core version — both are read-only
(`WP_REST_Server::READABLE`/`GET` only), take typed and sanitised input,
never accept or forward an `author__not_in` parameter, and aren't
consumed through core's batch-request mechanism. I still pinned to 7.0.2
because it patches the vulnerability at the core level either way — this
isn't a claim that the plugin's own endpoints were ever independently
vulnerable, just standard due diligence.

## Database Setup

The `db` service provisions a MySQL 8.0 database automatically on first
run, using the credentials below (development only — don't reuse these
in production):

| Setting  | Value                                     |
|----------|--------------------------------------------|
| Host     | `db` (or `localhost:3306` from the host)    |
| Database | `wordpress`                                 |
| User     | `wordpress`                                 |
| Password | `wordpress`                                 |
| Root pw  | `root`                                      |

phpMyAdmin is available at `http://localhost:8081` for inspecting the
database directly.

A second database, `wordpress_test`, holds the integration test suite's
data, kept separate from `wordpress` so running tests never touches dev
content. See [Testing Instructions](#testing-instructions) for the
one-time creation command.

### Retrieving credentials from Docker

The values above are also set as plain environment variables on the
running containers (development only — never do this for real secrets),
so you can read them straight from Docker instead of trusting this table
stays in sync with `docker-compose.yml`:

```console
docker compose exec wordpress printenv | grep WORDPRESS_DB_   # DB host/user/password/name, as WordPress sees them
docker compose exec db printenv | grep MYSQL_                # MySQL root/user/password/database, as the db container sees them
```

There's no equivalent lookup for the **WordPress admin** username/password
— see the note in [Setup Instructions](../README.md#quick-start) step 3, since
the official image doesn't expose those as environment variables.

### Importing a dump

Drop a `.sql` (or `.sql.gz`) file into `db/` and it's imported
automatically the first time the `db` container initialises an empty data
volume (via MySQL's `/docker-entrypoint-initdb.d` mechanism). This only
runs once per fresh volume — if `db_data` already exists, remove it first
(`docker compose down -v`) to trigger a re-import.

To import into a database that's already running, run this instead:

```console
docker compose exec -T db mysql -uwordpress -pwordpress wordpress < db/dump.sql
```

Dump files in `db/` are gitignored and stay local.

## Development Commands

Run these from `wp-content/plugins/course-discovery/`:

```console
composer install    # install plugin dependencies
composer test       # run the PHPUnit test suite
composer stan       # run PHPStan (level 8) against src/, using WordPress/ACF Pro stubs
```

Docker stack commands, run from the repository root:

```console
docker compose up -d       # start WordPress, MySQL, phpMyAdmin
docker compose down        # stop the stack
docker compose logs -f     # tail logs
```

Seeding dummy data (run from the repository root, needs the WordPress/ACF
runtime, so it runs inside the container rather than via composer):

```console
docker compose exec wordpress php wp-content/plugins/course-discovery/bin/seed.php
```

Creates a fixed set of Providers, Instructors, hierarchical Categories,
and Courses (varied prices, multiple/overlapping start dates,
multi-provider courses to exercise the derived-Location logic). Safe to
re-run — everything it creates is tagged with a `_course_discovery_seed`
post meta flag and purged before reseeding, so it never touches other
content and never duplicates. I regenerate content this way rather than
shipping a `.sql` dump on purpose: the same command reproduces the same
dataset on any environment, including the live deployment, without
transferring a database file around.

The specific Provider/Instructor/Course names, descriptions, prices, and
dates hard-coded in `bin/seed.php` are AI-generated placeholder demo
content — none of it represents real institutions, people, or courses.
Only the script's structure (tagging, purge-before-reseed, validating
dates through the `StartDate` value object) is functional code worth
reviewing.

## Testing Instructions

Three separate suites, because each needs a different environment.

**Unit tests** — pure PHP, no WordPress, run from the host:

```console
composer test
```

**Integration tests** — need a real WordPress bootstrap (`WP_UnitTestCase`,
real `WP_Query`/ACF/REST dispatch), so they run inside the container
against a dedicated test database:

```console
docker compose exec wordpress php wp-content/plugins/course-discovery/vendor/bin/phpunit \
  -c wp-content/plugins/course-discovery/phpunit-integration.xml.dist
```

(`composer test:integration` runs the same command, but only works from
inside the container, for the same ABSPATH/DB-host reasons.) The test
database (`wordpress_test` on the same `db` service, separate from the
dev `wordpress` database) needs creating once:

```console
docker compose exec -T db mysql -uroot -proot -e \
  "CREATE DATABASE IF NOT EXISTS wordpress_test; GRANT ALL PRIVILEGES ON wordpress_test.* TO 'wordpress'@'%';"
```

**End-to-end tests** — a real browser (Playwright) against a running
instance of the site, so they run from the host, outside Docker:

```console
cd wp-content/plugins/course-discovery/tests/e2e
npm install
npx playwright install chromium  # first time only
npm run test:e2e
```

Assumes the local stack is up and seeded (`bin/seed.php`) — the tests
assert against that exact dataset (16 courses, 3 tagged "Graphic
Design"). Point elsewhere with `COURSE_DISCOVERY_BASE_URL=https://...`.

**Current coverage:** 83 unit tests covering `Domain/ValueObject`
(`PostId`, `Price`, `StartDate`, `Location`, `CategoryTerm`),
`Domain/Model`'s `Course::locations()` derivation logic,
`Filter\FilterCriteria` parsing and its `isEmpty()` shared-fetch signal,
every concrete `Filter`'s contribution to the query builder, the
`FilterPipeline`'s end-to-end AND/OR composition,
`Query\CourseResultAssembler`'s filter/pagination math,
`Query\FilterOptionsProvider`'s option derivation given a pre-fetched
Course list, `REST\CourseTransformer`'s Course→JSON conversion,
`Migration\FilterIndexSync`'s row-computation logic,
`Field\CourseFieldGroup`'s start-date validation, and
`Security\CoreHardening`'s REST route-matching logic — all with no
WordPress bootstrap, since predicates and serialisation are tested
against fabricated `Course` objects. `composer stan` (PHPStan, level 8,
against the WordPress/ACF Pro stubs) runs alongside these as a second,
static gate — see Architectural Decisions.

Plus **41 integration tests** (`wp-phpunit` + `yoast/phpunit-polyfills`,
against the plugin's own real WordPress install) across nine suites:
`FilterPipelineIntegrationTest` (the brief's AND/OR composition against
real posts/ACF data — the highest-risk area), `CourseQueryBuilderIntegrationTest`
(search across all three text fields, real `tax_query` behaviour
including child-term inclusion, pagination math against a real result
set, ACF hydration end to end), `RestEndpointIntegrationTest` (the actual
registered routes dispatched through `WP_REST_Server`, not just direct
PHP calls), `StartDateFilterIntegrationTest` (chronological ordering and
single/multi start-date filtering), `FilterIndexSyncIntegrationTest`
(the migration creates both lookup tables, and saving/deleting/
unpublishing a real Course keeps them in sync via the real
`save_post_course`/`before_delete_post` hooks),
`ExtensibilityHooksIntegrationTest` (each of the five extensibility
examples the brief names — registering a new filter, modifying query
args, customising ordering, transforming raw criteria, altering filter
options — proven with a real third-party `add_filter()` callback that
never touches an existing class), `MalformedStartDateIntegrationTest` (a
start date written directly to postmeta, bypassing ACF's own validation
entirely, is skipped rather than crashing every page that lists courses),
`CourseListTableIntegrationTest` (the wp-admin Course list table's
Price/Providers/Locations/Start Dates columns render correctly against
real `WP_Post`/ACF data, including the numeric — not lexical — price
sort), and `CoreHardeningIntegrationTest` (an anonymous request to core's
`/wp/v2/users` is rejected, a logged-in administrator can still use it,
this plugin's own public routes are unaffected, and the `generator` tag
is actually suppressed).

### Strategy

- **Unit tests** — value objects (price, start date, slug wrappers) and
  individual `Filter` implementations, tested in isolation, no WordPress
  bootstrap required. This is where filter *logic* correctness (AND/OR
  composition, edge cases like an empty selection or an unknown value)
  gets covered cheaply and fast.
- **Integration tests** — filters and the query builder tested against a
  real WordPress test database (`WP_UnitTestCase`/wp-phpunit), asserting
  actual results from real `WP_Query`/`tax_query`/ACF data, each test
  creating its own fixtures rather than relying on `bin/seed.php`'s data.
  This is the layer that catches WordPress-specific surprises — meta
  query quirks, taxonomy joins — that unit tests structurally can't see.
  It's already caught one for real: see the `CourseSearchClause` incident
  in the Development Log below.
- **Feature tests** — folded into the integration suite.
  `RestEndpointIntegrationTest` exercises full filter requests end to end
  through the real REST server (`WP_REST_Server::dispatch()`), combined
  filters, pagination, and response shape. Admin-screen capability checks
  aren't covered yet.
- **End-to-end tests** —
  `wp-content/plugins/course-discovery/tests/e2e/` (Playwright): 19 tests
  across `keyboard-operability.spec.js` (every interaction via
  `page.keyboard`, never a mouse, against the plain `<details>`/
  `<summary>` Categories filter — see Architectural Decisions),
  `combobox-filters.spec.js` (the JS-enhanced Locations/Start Dates
  `role="combobox"`/`role="listbox"` widget: correct ARIA wiring,
  `aria-expanded`/`aria-activedescendant` tracking, arrow-key/Space/
  Escape keyboard behaviour, chronological start-date ordering, and that
  the hidden native checkbox — not just the visible widget — actually
  carries the selection into a form submission),
  `filter-narrows-results.spec.js` (a category filter narrows to the
  right courses, combining a checkbox-based Categories filter with a
  combobox-based Locations filter is AND not OR, Reset restores the full
  set), and `card-rendering-parity.spec.js` (the server-rendered card and
  the JS-re-rendered card, after a JS-driven filter, show the same fields
  in the same order — see Architectural Decisions). Run via
  `npm test:e2e` from that directory against a running instance
  (`COURSE_DISCOVERY_BASE_URL` to point at something other than
  `localhost:8080`).

**High-risk areas** — the filter AND/OR composition logic; start date
parsing/formatting and chronological ordering of the `{month}-{year}`
combobox; the derived Location-from-Provider relationship; any custom SQL
in the lookup tables (highest regression risk, since it bypasses
`WP_Query`'s own testing surface).

**Regression prevention** — each `Filter` implementation ships with a
fixed fixture set (known Courses/Providers/Locations) and a table of
input-selection → expected-result-IDs cases (`tests/Unit/Filter/*Test.php`),
run via `composer test`. Query-*shape* assertions, not just result
counts, are used for the filters most likely to regress silently —
`CategoryFilterTest`, for example, asserts the exact `tax_query` array
produced, not just which courses come back, since a wrong-but-similar SQL
join can still return plausible-looking results.
`.github/workflows/ci.yml` runs unit + PHPStan, the integration suite,
and the full Playwright suite in three separate jobs on every push/PR —
see Architectural Decisions for how it gets a real WordPress core and ACF
into the integration/e2e jobs without either depending on a live install.

**Testing new filters** — every filter implements the same `Filter`
contract (see Architectural Decisions), so each has its own focused unit
test following the same pattern: apply the filter to a
`CourseQueryBuilder` with given criteria, then inspect the builder's
state via its `taxQuery()`/`searchTerm()`/`postFilterPredicates()`
getters (for a tax_query- or search-based filter) or invoke the
predicate it registered against fabricated `Course` objects (for an
in-PHP one) — see `tests/Unit/Filter/*Test.php` for the existing five. A
new filter follows the same template rather than needing bespoke test
plumbing invented from scratch. There isn't a single generic contract
test that runs automatically against every registered filter — that
would be a reasonable follow-up (a shared test trait/base asserting "no
criteria ⇒ no contribution" and similar invariants) rather than something
I built for this exercise.

## Production Deployment

The plugin has also been deployed on
shared cPanel hosting rather than Docker — that environment has no
Docker/root access, so WordPress, the plugin, and ACF run directly under
PHP-FPM, against their own isolated MySQL database. Same codebase, same
plugin/theme, seeded with `bin/seed.php`.

**HTTPS** runs on a self-managed Let's Encrypt certificate
([acme.sh](https://github.com/acmesh-official/acme.sh), installed under
the account's home directory, no root needed) rather than cPanel's
built-in AutoSSL. AutoSSL is disabled at the hosting-package level on this
account (`uapi SSL get_autossl_problems` → `"You do not have the feature
'autossl'"`), and re-disables itself even after Namecheap support
manually re-enables it — so I stopped relying on it. `acme.sh` issues the
cert via HTTP-01 webroot validation and installs it through `uapi SSL
install_ssl`, a separate API from the gated AutoSSL feature, so it works
regardless. A reload hook re-installs the renewed cert into cPanel
automatically after every renewal, so this shouldn't need manual
attention going forward. This matters more than it might for a
non-`.dev` domain: `.dev` is on every major browser's hardcoded
HSTS-preload list, so a broken cert makes the site completely unreachable
even over plain HTTP — there's no insecure fallback a real visitor's
browser will allow.
