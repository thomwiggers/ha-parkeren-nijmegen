# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
uv sync                        # install dev deps
uv run pytest                  # run all tests
uv run pytest tests/test_api.py::test_fetch_all_success -v  # single test
uv run ruff check custom_components/ tests/   # lint
uv run ruff format custom_components/ tests/  # format
```

## Commit / PR conventions

- Squash-merge only (repo setting) — each PR becomes exactly one commit on `main`.
- PR titles must be conventional-commit style: `<type>: <description>`, type one of
  `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `build`, `ci`, `chore`, `style`, `revert`.
  Enforced by `.github/workflows/pr-title-lint.yaml`; non-conforming titles fail the check.
- Releases are cut automatically by `python-semantic-release` (`.github/workflows/ci.yaml`,
  `release` job) from `feat`/`fix`/`BREAKING CHANGE` commits on `main` since the last tag.
  Never hand-bump `version` in `manifest.json` or `pyproject.toml` — the release job does
  this, tags `vX.Y.Z`, updates `CHANGELOG.md`, and creates the GitHub Release. A push with
  no releasable commit type is a no-op (no release cut), by design.
- Config: `[tool.semantic_release]` in `pyproject.toml`.

## Architecture

Standalone Home Assistant custom integration for Nijmegen visitor parking. No external library — all HTTP logic lives here.

**Key design constraint:** Nijmegen's DVS Portal returns `HTTP 500 + Content-Type: text/html` when the session cookie expires (not 401/403). `api.py:_post()` detects this and re-logs in silently before retrying. This is the core fix the integration exists to provide.

### Auth flow

Cookie-based (not token). `login()` POSTs to `/DVSPortal/api/login` with `{identifier, loginMethod: 2, password, permitMediaTypeID}`. The server sets a `DVS-Cookie` session cookie and an `Xsrf-DVSPortal` CSRF cookie on the response. The XSRF cookie name is discovered from `/DVSPortal/app.env.js` before login. All subsequent requests carry the cookies automatically (a dedicated aiohttp session per config entry, so the jar is not shared with other integrations) plus an explicit `X-XSRF-TOKEN` header whose value is URL-decoded from the cookie. The XSRF token is bound to the logged-in identity, so `login()` deletes any XSRF cookie it holds *before* the login request, and keeps the fresh one the login response sets (the portal sets it as `__Host-Xsrf-DVSPortal`; `GET /DVSPortal/api/login/info` no longer issues one). Deleting it *after* login throws the fresh token away, and every write is then rejected with 401. If no token is held, `_get_xsrf_token()` still falls back to `GET login/info`. As of 2026-12, `/DVSPortal/app.env.js` returns 404, so the cookie name stays at the `Xsrf-DVSPortal` default and is matched by suffix.

### Module responsibilities

| File | Responsibility |
|------|---------------|
| `api.py` | All HTTP: XSRF discovery, login, `_post` with 500+HTML re-auth, fetch/mutate |
| `coordinator.py` | `DataUpdateCoordinator` — polls every 5 min, converts `AuthError` → `async_start_reauth` |
| `sensor.py` | Seven entities: active/future reservations, remaining time (hours), zone state, chargeable window timestamps, favorites |
| `config_flow.py` | Config flow + reauth flow; persists `permit_media_code` and `permit_media_type_id` |
| `__init__.py` | Entry setup (login → coordinator → sensors → services), teardown |
| `services.py` | `start_reservation` / `end_reservation` HA service handlers |
| `models.py` | Frozen dataclasses: `ZoneBlock`, `Permit`, `Reservation`, `Favorite`, `CoordinatorData` |

### API response shape

Login and `getbase` both return `{Permits: [{ZoneCode, BlockTimes, PermitMedias: [{TypeID, Code, Balance, ActiveReservations, LicensePlates}]}]}`. The integration always uses `Permits[0]` and `PermitMedias[0]`. Timestamps from the API are UTC with a `Z` suffix; they're parsed to timezone-aware `datetime` objects and stored as UTC throughout.

### Testing

Uses `pytest-homeassistant-custom-component` + `aioresponses`. All tests are async (`asyncio_mode = auto`). Fixtures in `tests/conftest.py` include `SAMPLE_PERMIT_DATA` (real API shape) and `api_client` (pre-authenticated API instance with `permit_media_type_id=7`).
