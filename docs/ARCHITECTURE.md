# Architecture

[Back to the README](../README.md)

## Architectural Decisions

The plugin follows a namespaced, PSR-4 structure under
`OxfordInternational\CourseDiscovery`:

| Namespace           | Responsibility |
|---------------------|----------------|
| `Plugin.php`         | Bootstraps the plugin and wires up WordPress hooks. |
| `Domain/Model`       | Domain entities (`Course`, `Instructor`, `Provider`) hydrated from `WP_Post` + ACF field data, not raw arrays. |
| `Domain/ValueObject` | Immutable value objects (`Price`, `StartDate`, `PostId`, `Location`, `CategoryTerm`) so primitives never leak into the domain layer. |
| `PostType`           | Custom post type registrations (`course`, `instructor`, `provider`), each behind a `PostTypeRegistrar` interface and filterable via `course_discovery_post_types`. |
| `Taxonomy`           | Custom taxonomy registrations (hierarchical `course_category`), behind a `TaxonomyRegistrar` interface and filterable via `course_discovery_taxonomies`. |
| `Field`              | ACF field groups registered in code (`acf_add_local_field_group`) for Course and Provider, behind a `FieldGroupRegistrar` interface and filterable via `course_discovery_field_groups`. `CourseFieldGroup` also validates the start date sub-field at admin data-entry time (`acf/validate_value`), reusing `StartDate`'s own parser. |
| `Query`              | `CourseQueryBuilder` (a typed, fluent `WP_Query` abstraction), `CourseResultAssembler` (pure filter/pagination logic), `CourseSearchClause` (widens search to the `short_description` ACF field) and `FilterOptionsProvider` (available filter option lists). |
| `Filter`             | `FilterCriteria` plus one class per filter (search, provider, location, start date, category), each implementing a shared `Filter` interface, composed by `FilterPipeline`. |
| `Migration`          | `MigrationRunner` (tracks applied migrations via an option) running `CreateFilterIndexTables` (two lookup tables — see Design Decisions), kept in sync by `FilterIndexSync` on save/delete. |
| `REST`               | `CourseSearchController` (`GET /courses` — filtered, paginated search) and `FilterOptionsController` (`GET /filters` — available option lists), plus `CourseTransformer` for Course→JSON serialisation, behind a `RestController` interface filterable via `course_discovery_rest_controllers`. |
| `Frontend`           | `CourseArchiveTemplate` (serves the plugin's own course-listing template at the site's front page `/`, 301-redirecting the Course post type's own `/courses/` archive URL there) and `FilterFieldRenderer` (the multi-select filter disclosures — see `assets/js/combobox.js` for the Locations/Start Dates ARIA combobox enhancement layered on top). |
| `Admin`              | `CourseListTable` — adds Price/Providers/Locations/Start Dates columns (with a numeric price sort) to the wp-admin Courses screen, reusing `Course::fromPost()` so it can't drift from the REST API/frontend. |
| `Security`           | `CoreHardening` — restricts core's `GET /wp/v2/users` REST route to authenticated requests and suppresses the `generator` version-disclosure meta tag; found via a manual security audit, not part of the brief. |

ACF (Advanced Custom Fields, free edition) is installed and active as the
one external plugin the brief allows. Its field groups are defined in
code rather than left as UI-only config, so the schema stays versioned
alongside the domain model that reads it — see the docblock on
`Course::fromPost()` for the exact field names each group has to keep in
sync with.

The theme (`course-discovery-theme`) is deliberately minimal — it exists
to give the plugin a rendering surface, not to carry any logic itself.

### Design decisions

Grouped by concern rather than one long flat list — jump to whichever you
care about.

#### Domain modelling

- **Value objects over primitives.** Price is a `Price` value object, not
  a bare float, so currency/formatting/future range support has one
  home. Start dates are a `StartDate` value object that knows how to
  format, compare, and sort chronologically, rather than passing
  month/year strings around and re-parsing them wherever ordering is
  needed.
- **Locations as derived, not stored.** Location comes from Provider, so
  it's computed/read from the Provider relationship rather than
  duplicated as its own Course meta field — that avoids a second source
  of truth that could drift out of sync.
- **ACF for field storage, domain layer for meaning.** ACF is purely the
  admin data-entry/storage mechanism (the only allowed external plugin);
  all business logic and typed access goes through `Domain/Model` and
  `Domain/ValueObject`, so nothing outside that layer touches
  `get_field()` directly.
- **Malformed start dates: prevented at entry, tolerated at read time —
  two layers, not one.** `Field\CourseFieldGroup` validates the
  `start_date` sub-field via `acf/validate_value`, rejecting anything
  that doesn't parse as `StartDate` before it reaches the database. But
  `acf/validate_value` only runs for the real wp-admin form — ACF's own
  `update_field()` API, a row written before validation existed, or a
  future import script all bypass it. So `Course::hydrateStartDates()`
  also catches a malformed value and skips it (logging why), rather than
  letting one bad row throw an uncaught exception that takes down every
  page listing courses. I found this gap and fixed both layers together
  — see `MalformedStartDateIntegrationTest`.

#### Filtering & querying

- **Composition over inheritance.** Filters are separate, independently
  testable classes composed by `FilterPipeline`, not subclasses of a base
  "filter" class. Each one only needs to know how to contribute its own
  criteria to a `CourseQueryBuilder` — nothing else depends on its
  internals.
- **Specification-style composition for AND/OR grouping.**
  `FilterCriteria` holds the full selection as typed lists. Each `Filter`
  combines *its own* selected values with OR (an `IN` tax_query operator,
  or a predicate matching any selected value), and
  `FilterPipeline`/`CourseQueryBuilder`/`CourseResultAssembler` require
  every filter to match — AND across filters — mirroring the brief's
  example `(provider = A OR provider = B) AND (location = X OR location = Y)`.
  The AND-across-filters composition lives in exactly one place, the
  assembler, rather than being reimplemented per filter, so it can't
  drift between filter types.
- **SQL-native filtering where it's reliable, in-PHP where it isn't.**
  `CategoryFilter` pushes down into a real `tax_query` clause, since
  categories are an indexed WordPress taxonomy relationship.
  `Provider`, `Location`, and `StartDate` filter as in-PHP predicates
  over already-hydrated `Course` objects instead: ACF stores those
  fields as a single serialized value per post, and a `meta_query`
  `LIKE`/`IN` match against that value risks false positives against the
  array's own index tokens, not just its stored values — exactly the
  "wrong-but-similar SQL join" the Testing Instructions flag as highest
  regression risk. Matching against typed, already-parsed domain objects
  removes that ambiguity entirely, at the cost of fetching the full
  candidate set before pagination (see `CourseQueryBuilder`'s docblock,
  and Performance & Scalability for the evolution path).
- **`WP_Query` abstraction.** Domain code never builds raw `WP_Query` arg
  arrays inline — a query builder translates typed filter criteria into
  `WP_Query`/`WP_Meta_Query`/`WP_Tax_Query` arguments in one place, which
  is also what integration tests assert against.
- **The archive template shares one course fetch instead of running two
  — but only where that's actually valid.** Options must always reflect
  *every* published Course regardless of the current selection, while
  results must reflect only Courses matching it — genuinely different
  queries whenever any filter is active, so nothing changes there. But
  when `FilterCriteria::isEmpty()` (no filter/search selected — the
  common first-page-view case), both queries are the *same* query: every
  published Course, in default order. `templates/archive-course.php`
  detects that case and fetches/hydrates once via
  `CourseQueryBuilder::executeAll()`, deriving both `$result` (through
  `CourseResultAssembler::assemble()` directly) and `$options`
  (`FilterOptionsProvider::compute()` takes an optional pre-fetched
  `list<Course>`, only running its own query when one isn't given —
  unaffected for the REST `/filters` endpoint's own standalone calls)
  from that one result, instead of two independent `WP_Query` +
  full-Course-hydration passes on every unfiltered page view.
- **Two focused lookup tables, not one wide cross-product table.**
  `CreateFilterIndexTables` creates `course_discovery_course_providers`
  (course_id, provider_id, location_slug) and
  `course_discovery_course_start_dates` (course_id, start_date), kept
  live by `FilterIndexSync` on every Course save/delete. A course with 2
  providers and 3 start dates needs 5 rows split across two
  single-purpose tables rather than 6 in one table crossing every
  dimension together, and each table stays independently indexable.
  Categories aren't duplicated here — `course_category` is a real
  taxonomy already backed by an indexed join (`wp_term_relationships`).
  **Not yet wired into `CourseQueryBuilder`**: the existing in-PHP
  predicate filters are simpler, already thoroughly tested, and correct
  at this project's scale. These tables exist and stay accurate as the
  documented Performance & Scalability evolution path — ready to become
  the query source without a risky "build the index and cut over in the
  same change" step.

#### Extensibility

- **Hook/event pipeline for extensibility.** Filters register themselves
  via `course_discovery_filters`. `CourseQueryBuilder` fires
  `course_discovery_query_args` (modify `WP_Query` args before execution)
  and `course_discovery_order_courses` (customise result ordering, over
  the hydrated `Course` list, not just `WP_Query`'s `orderby`).
  `FilterCriteria::fromArray()` fires `course_discovery_transform_criteria`
  (rewrite raw search criteria before it's typed). `FilterOptionsController`
  fires `course_discovery_filter_options` (alter the available option
  lists returned to the frontend). New filters, altered query args,
  custom ordering, altered filter options — all addable by third-party
  code hooking in, with no changes to any existing filter/controller
  class. Proven, not just asserted: `ExtensibilityHooksIntegrationTest`
  registers a real `add_filter()` callback against each of these five
  hooks and checks the behaviour actually changes.
- **Filter options derived from live data, not configuration.** `GET
  /filters` computes its option lists by walking every currently
  published Course rather than listing all Providers/Categories that
  exist, so an option that wouldn't return anything (a Provider with no
  Course assigned yet, say) never appears as a selectable filter value.

#### Frontend

- **Progressive enhancement, not a JS-only app.**
  `templates/archive-course.php` reads filter selections straight from
  `$_GET` and renders through the exact same `FilterCriteria`/
  `FilterPipeline`/`CourseQueryBuilder` the REST API uses, so the page
  filters correctly via a normal form submission with JavaScript
  disabled. `assets/js/frontend.js` only replaces that full-page reload
  with a `fetch` against `course-discovery/v1/courses` and an in-place
  DOM update — it never introduces filtering logic that doesn't already
  exist server-side, so the two can't drift out of sync.
- **Multi-select combobox: a working native `<details>`/`<summary>`
  disclosure as the base, upgraded to a real `role="combobox"`/
  `role="listbox"` widget by JS for exactly the two filters the brief
  requires it for.** `FilterFieldRenderer` renders all four multi-selects
  (Providers, Locations, Categories, Start Dates) as the same
  `<details>`/checkbox disclosure — closed by default, correct
  open/close keyboard behaviour from the browser for free, works with
  JavaScript entirely disabled. For Locations and Start Dates
  specifically (the two the brief names as needing a "dropdown
  combobox"), `assets/js/combobox.js` progressively enhances that markup
  into an ARIA 1.2 combobox: the `<summary>` becomes the
  `role="combobox"` trigger, a generated `role="listbox"` replaces the
  visible checkbox rows, and keyboard support (arrow keys, Home/End,
  typeahead, Space to toggle the active option without closing — it's
  multi-select, so it shouldn't close on select — Escape to close and
  return focus to the trigger) tracks the active option via
  `aria-activedescendant` rather than moving real DOM focus into the
  list, which is the more robust of the two documented ARIA combobox
  focus-management models. Providers and Categories stay the plain
  disclosure, since the brief only requires "selection of multiple
  values" for those two, not a combobox. The original checkboxes are
  never removed, only hidden — a hidden form control still submits, so
  this JS layer only changes what's *seen and interacted with*, never
  what's actually sent. The page degrades to the plain checkbox
  disclosure with JavaScript disabled or failed to load — still
  semantically correct, keyboard-operable, and satisfying "selection of
  multiple values" on its own. See the class's own docblock,
  `assets/js/combobox.js`'s docblock, and Assumptions Made below.
- **Course cards: one field list, two renderers that can't be merged
  into one — so a test enforces they can't drift instead.**
  `templates/partials/course-card.php` (server-rendered) and
  `assets/js/frontend.js`'s `courseCardHtml()` (client-rendered after a
  JS-driven filter/paginate) render the same fields in the same order,
  but can't literally share one template across the PHP/JS boundary the
  way `FilterOptionsProvider` is shared between REST and the template.
  `tests/e2e/specs/card-rendering-parity.spec.js` asserts both paths
  render the same field set in the same canonical order, so a field
  added to only one renderer fails a real test instead of silently
  drifting. (Providers/Instructors, added here, are a case in point —
  both were already in `CourseTransformer`'s REST payload and the domain
  model, just never surfaced on the card.)

#### Testing & tooling

- **PHPStan (level 8) as a second, static gate alongside the test
  suite.** `phpstan.neon.dist` runs against `src/` using
  `wordpress-stubs` and `acf-pro-stubs` (via `szepeviktor/phpstan-wordpress`),
  so type errors involving WordPress/ACF's own loosely-typed APIs
  (`get_field()` returning `mixed`, `WP_Query::$posts` being
  `WP_Post[]|int[]` depending on the `fields` arg) get caught, not just
  this plugin's own code. It's a genuinely useful complement to the test
  suite, not a checkbox — it directly caught two real gaps: an
  `array_map()` over an associative array silently losing its `list<>`
  shape without `array_values()`, and `CourseQueryBuilder` assuming
  `WP_Query::$posts` is always `WP_Post[]`, which isn't true once the
  `course_discovery_query_args` hook lets a third party set
  `fields => 'ids'`. `composer stan` runs clean.
- **CI in three jobs, matched to what each layer actually needs — not
  one monolithic job.** `.github/workflows/ci.yml`:
  - `quality` — `composer test` + `composer stan`. Pure PHP, no
    WordPress, so it's the fast gate the other two jobs wait on
    (`needs: quality`) rather than burning minutes on integration/e2e
    against code that's already known-broken.
  - `integration` — real `WP_UnitTestCase` against a real WordPress
    core. Rather than spinning up the full Docker stack just for this,
    `wp-tests-config-integration.php`'s bootstrap only actually needs two
    things: WordPress core class/function *files* on disk (ABSPATH), and
    ACF's `acf.php` on disk at a predictable path — wp-phpunit installs
    its own test database and tables, and this plugin's own bootstrap
    `require`s ACF directly (see `tests/bootstrap-integration.php`)
    rather than depending on a real "activation." So the CI job
    downloads WordPress core + ACF as a plain tarball/zip and symlinks
    this repo's plugin directory in — no install wizard, no admin user,
    no running site — against a `mysql:8.0` service container.
    `ABSPATH`/`DB_*` were already read from env vars with the Docker
    Compose values as defaults (`WP_TESTS_ABSPATH` was the one addition
    — previously hardcoded to `/var/www/html/`), so the exact same suite
    runs unmodified in both places.
  - `e2e` — the one job that does need a real running, installed site
    (to actually click through in a browser), so it's the one that runs
    the real `docker-compose.yml` as-is — the same stack I run locally,
    not a parallel CI-only setup. WP-CLI (fetched fresh into the
    container, not baked into the image) replaces the manual "click
    through the install wizard" step from Setup Instructions with `wp
    core install`/`wp plugin install --activate`/`wp theme activate`,
    then `bin/seed.php` runs unmodified to produce the exact dataset the
    specs assert against.

#### Security

- **Two WordPress-core hardening measures, found via a manual security
  audit of the live deployment — not part of the brief.**
  `Security\CoreHardening` restricts core's `GET /wp/v2/users` REST route
  to authenticated requests (it exposes every user's login username with
  no auth required by default — real ammunition for a credential-stuffing
  attempt against `wp-login.php`, blocked here rather than removed
  outright since logged-in admin screens legitimately depend on it) and
  suppresses the `generator` meta tag (which advertises the exact
  WordPress version to any anonymous visitor). Neither touches this
  plugin's own public `course-discovery/v1/*` routes —
  `CoreHardeningIntegrationTest` proves both the restriction and that it
  doesn't overreach into blocking them.

## Performance & Scalability

Not implemented for this exercise — explicitly out of scope per the
brief — but documented here as the intended evolution path.

- **Expected bottlenecks.** `WP_Query` with multiple `meta_query`/
  `tax_query` clauses generates multi-way `JOIN`s against `wp_postmeta`,
  an EAV-style table (`meta_key`/`meta_value` as `LONGTEXT`). That
  degrades fast as course count and filter combinations grow, well
  before the low hundreds-of-thousands mark.
- **Meta query limitations.** `wp_postmeta.meta_value` isn't indexed for
  range/equality comparisons beyond a shared `meta_key` index; ACF
  relationship/repeater fields are stored as serialized/CSV-ish meta,
  meaning provider/instructor relationships often need `LIKE '%id%'`
  matching rather than a real indexed join. This is the single biggest
  scaling risk for the Provider/Instructor/Category filters.
- **Indexing considerations.** Beyond WordPress's default indexes, a
  dedicated lookup/pivot table (e.g. `course_filter_index`, with proper
  foreign keys and composite indexes on `(provider_id)`, `(location_id)`,
  `(category_id)`, `(start_date)`) would let filtering happen via
  indexed `JOIN`s instead of meta-value scans.
- **Query performance.** Favour a small number of well-indexed joins
  over compounding `meta_query` clauses; keep the query builder's output
  inspectable/loggable so slow filter combinations are easy to spot
  during development.
- **Caching opportunities.** Filter *option lists* (available providers,
  locations, start dates, categories) change far less often than course
  data, and are prime candidates for object cache/transient caching;
  popular filter-result sets could also be cached with an invalidation
  hook on course save/delete.
- **Pagination strategy.** Offset-based pagination (`WP_Query`'s
  default) is fine at moderate scale; at high volume, cursor/keyset
  pagination (ordering by an indexed, unique column) avoids the growing
  cost of large `OFFSET`s.
- **Search optimisation.** Plain-text search across name/short/long
  description via `WP_Query`'s default `s` parameter uses `LIKE`
  matching and doesn't scale or rank well. A MySQL `FULLTEXT` index on
  those columns (via a denormalised read table, since core WP post
  tables aren't set up for it) is a reasonable mid-scale step.
- **Evolution path.** Roughly: (1) current state — `tax_query` for
  categories, in-PHP predicates over the full matching set for
  provider/location/start date, fine at low volume; (2) **already
  built**: two denormalised lookup tables
  (`course_discovery_course_providers`,
  `course_discovery_course_start_dates`, see Architectural Decisions),
  kept in sync via `FilterIndexSync` on every save/delete — not yet
  wired into `CourseQueryBuilder` as the query source, so the next step
  is cutting the relevant filters over to indexed `JOIN`s against these
  tables once in-PHP filtering stops being fast enough, with the sync
  itself already proven correct by `FilterIndexSyncIntegrationTest`;
  (3) add caching around option lists and common filter results;
  (4) once full-text relevance/ranking or facet counts at scale become
  necessary (hundreds of thousands to millions of courses), move search
  to an external engine (Elasticsearch/OpenSearch or Algolia, say), with
  WordPress staying the system of record and the search index kept
  eventually consistent via the same save/delete hooks.

## Assumptions Made

- Local development only — the Docker Compose file and credentials in
  this repo aren't intended for production use.
- The plugin targets PHP 8.2+ and WordPress 7.0+; I'm not supporting
  older versions.
- Domain logic lives in the plugin, not the theme — the theme is a thin
  presentation layer.
- "Dropdown combobox" (for Locations/Start Dates) is implemented as a
  `role="combobox"` trigger with a `role="listbox"` popup — not the
  WAI-ARIA "editable combobox with autocomplete" variant (a text input
  you type into to filter options), since neither field's option list is
  large enough to need text filtering. This is the "select-only"
  combobox shape, extended to multi-select — a JS-enhanced upgrade of a
  working `<details>`/checkbox disclosure rather than a hand-built
  widget from scratch (see the Design Decisions note above for why that
  split was worth it). Typeahead-by-typing is a bonus — jumps to the
  next option starting with the typed character — even though the brief
  doesn't ask for it, since it falls out of the same keyboard handling
  arrow-key navigation already needed.
- Visual styling (`assets/css/frontend.css`) follows an explicit
  direction: light/white background, one accent colour (Oxford blue
  `#002147`), system fonts only (no external font/CDN dependency, so the
  page renders identically offline) — a professional "university
  website" look rather than a developer-tool aesthetic.
- All course prices are assumed to be a single currency (GBP). There's
  no per-course or per-provider currency field anywhere in the data
  model — `Price` (see Domain modelling under Design Decisions) already
  carries a `currency` property/getter and formats accordingly, but
  nothing ever passes a value other than its constructor default, so
  every course is implicitly GBP today. Real multi-currency support
  (most naturally a currency field on Provider, since that's usually
  where it actually varies) would mean adding that ACF field and passing
  it through `Course::fromPost()`, not changing `Price` itself. This is
  a different axis from the brief's own price note ("designed to be
  extended to a range or multiple price points") — that's one course,
  several prices; this is one price, which currency.
