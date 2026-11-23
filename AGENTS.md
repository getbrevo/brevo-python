# AGENTS.md: brevo-python

Instructions for AI coding agents working in, or with, this repository. For human-oriented docs see [README.md](README.md).

## What this is

`brevo-python` is the official Python SDK for the [Brevo API](https://developers.brevo.com). It is **generated** from Brevo's OpenAPI definition with [Fern](https://buildwithfern.com). Most of `src/` is generated and is overwritten on every regeneration.

- Package: `brevo-python` on PyPI; import as `brevo`
- Main classes: `Brevo` (sync) and `AsyncBrevo` (async)
- Authentication: API key (`api_key`) or OAuth 2.0 machine-to-machine (`client_id` and `client_secret`)
- Base URL: `https://api.brevo.com/v3`
- Runtime: Python 3.10 or later; built on `httpx` and `pydantic`

## Using the SDK (for code that depends on it)

- Import with `from brevo import Brevo, AsyncBrevo` and create the client with `Brevo(api_key=...)`. Read the key from your own environment, for example `os.environ["BREVO_API_KEY"]`; the SDK does not read an API key variable itself.
- For OAuth 2.0 M2M, pass `client_id` and `client_secret`, or set `BREVO_CLIENT_ID` and `BREVO_CLIENT_SECRET`. Use one authentication method per client.
- Resources are attributes on the client: `client.contacts`, `client.transactional_emails`, `client.email_campaigns`, and so on. Methods take keyword arguments: `client.<resource>.<method>(...)`. With `AsyncBrevo`, `await` the same call. See [reference.md](reference.md) for every method.
- Request types live in the resource modules, for example `from brevo.transactional_emails import SendTransacEmailRequestSender`.
- Failed calls raise `ApiError`, with `status_code`, `body` and `headers`.
- Defaults: 60 second timeout (unless you pass your own `httpx` client), and 2 retries on `408`, `409`, `429` and `5xx` with exponential backoff. Override with the `timeout` and `max_retries` arguments, or per call with `request_options`.
- Never hard-code API keys.

Machine-readable docs: <https://developers.brevo.com/llms.txt> (append `.md` to any docs page URL for clean Markdown).

## Repository layout

```
src/brevo/client.py     Brevo and AsyncBrevo (generated)
src/brevo/<resource>/   one package per API area (generated)
src/brevo/types/        shared models (generated)
src/brevo/core/         HTTP client, retries, serialization (generated)
src/brevo/errors/       error classes (generated)
tests/                  tests (generated, plus tests/custom)
reference.md            method reference (generated)
pyproject.toml          Poetry project definition (generated)
README.md               hand-written
AGENTS.md               hand-written
changelog.md            hand-written
banner.png              hand-written
.fernignore             lists the files Fern must not overwrite
```

## Working in this repo

**Do not edit generated files** (everything under `src/`, `reference.md`, `pyproject.toml`, `.github/`). Changes there are overwritten by the next regeneration. If generated code is wrong, open an issue; the fix belongs in the generator configuration.

Files listed in `.fernignore` are maintained by hand and survive regeneration. If you add another hand-written file, add it to `.fernignore`.

The project uses Poetry. Development tools are `pytest`, `mypy` and `ruff`, configured in `pyproject.toml`:

```sh
poetry install          # install dependencies
poetry run pytest       # run the tests
poetry run mypy src     # type check
poetry run ruff check   # lint
```

## Releasing

Maintainers release by pushing a version tag such as `v5.1.0`; CI publishes the package when a tag is pushed. Do not create tags or releases, or publish the package, unless a maintainer asks you to.

## Boundaries

- Do not commit secrets, tokens or API keys.
- Do not make breaking changes to generated code by hand.
- Do not change `.github/workflows/` by hand; it is generated.
