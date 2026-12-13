# Course Discovery

Course search and filtering for an EdTech platform, built as a WordPress plugin with a small companion theme. This was my pre-interview exercise for Oxford International.

- Typed domain model instead of raw `WP_Post` and ACF arrays
- Composable filter pipeline: search, category, provider, location, start date
- REST endpoint and a filtering front end
- PHPStan level 8, with unit, integration and end-to-end tests

![Course listing with search and filter controls above a grid of course cards](docs/screenshot.png)

## Quick start

1. Clone this repository.
2. Start the stack from the repository root:

   ```console
   docker compose up -d
   ```

3. Visit **http://localhost:8080/wp-admin/install.php** and complete the
   WordPress install wizard (site title, admin username/password/email).
   **Note your own admin credentials here** — the official WordPress
   Docker image has no environment variable to pre-seed or recover the
   admin password later (unlike the database credentials — see
   [Retrieving credentials from Docker](docs/DEVELOPMENT.md#retrieving-credentials-from-docker)),
   so this install step is the only point they're set. If you forget them,
   either use wp-admin's "Lost your password?" link (needs outbound
   email/SMTP, not configured by default here) or just start over —
   `docker compose down -v && docker compose up -d`, then this same
   install step and `bin/seed.php` (see
   [Development Commands](docs/DEVELOPMENT.md#development-commands)), rebuilds the whole
   environment from scratch in a couple of minutes.
4. Log in to `/wp-admin/` and activate:
   - **Plugins → Course Discovery**
   - **Appearance → Themes → Course Discovery Theme**
5. Install and activate **Advanced Custom Fields** (free edition) via
   **Plugins → Add New → search "Advanced Custom Fields"**. This is the
   one external plugin the brief allows, and the Course/Provider field
   groups (registered in code by the plugin) only appear once it's active.
6. Visit **http://localhost:8080** to confirm the front end renders under
   the Course Discovery theme.

| Service    | URL                                              |
|------------|---------------------------------------------------|
| Site       | http://localhost:8080                              |
| WP Admin   | http://localhost:8080/wp-admin/                    |
| phpMyAdmin | http://localhost:8081                              |
| MySQL      | `localhost:3306` (from host) / `db:3306` (in-network) |

## Documentation

| Guide | Covers |
|-------|--------|
| [Architecture](docs/ARCHITECTURE.md) | Design decisions, performance, assumptions |
| [Development](docs/DEVELOPMENT.md) | Requirements, database, commands, testing, deployment |
| [Development log](docs/DEVELOPMENT-LOG.md) | How it was built |
