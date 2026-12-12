# Exchange Rate API for GPT Actions

This POC project is a lightweight REST API that exposes two focused currency endpoints for use in a GPT Action:

- GBP to ZAR
- USD to ZAR

It demonstrates calling an API from an OpenAI GPT Action and from a Dimagi Open Chat Studio (OCS) Custom Action (https://github.com/dimagi/open-chat-studio).

## Contents

- [Prerequisites](#prerequisites)
- [Setup](#local-setup-windows--vs-code)
- [Run and test](#run-and-test)
- [How it works](#architecture-overview)
- [API endpoints](#api-surface)
- [Authentication and errors](#authentication-design)
- [OpenAPI contract](#openapi-contract)
- [More testing options](./tests/README.md)

## What This Project Demonstrates

- Design: wraps a third-party exchange-rate provider behind an internal API.
- OpenAPI 3.1 specification for GPT Action compatibility. See [OpenAPI](#openapi-contract).
- Security: protected endpoints with HTTP Bearer token. See [Auth Design](#authentication-design)
- Easy deployment: hosted verification path on [PythonAnywhere](./tests/README.md#4-api-client-test-with-pythonanywhere).
- Testing layers: [see here](./tests/README.md)
- Pre-commit hooks for linting and secret scanning. See [AGENTS.md](./AGENTS.md#useful-commands).
- Keys are loaded from environment variables or a local `.env` file (git-ignored). See [Runtime configuration](./AGENTS.md#runtime-configuration).

## Prerequisites

- Windows with VS Code (the setup commands below use PowerShell)
- Git
- Python 3.10+
- ExchangeRate-API key: https://v6.exchangerate-api.com

Only for some tasks:

- GPT Actions account, to demonstrate a GPT Action: https://chatgpt.com/gpts
- PythonAnywhere account, for hosted testing: https://www.pythonanywhere.com
- VS Code Jupyter extension, to run the notebooks in `tests/`

## Local Setup (Windows + VS Code)

1. Get the code:

    ```console
    git clone https://github.com/lisa-jwayela/ExchangeRateAPIforGPT.git
    cd ExchangeRateAPIforGPT
    ```

2. Create and activate a virtual environment:

    ```console
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    python -m pip install --upgrade pip
    ```

3. Install the packages and the pre-commit hooks:

    ```console
    pip install flask requests python-dotenv pytest ipykernel pre-commit
    pre-commit install
    ```

4. Set the two keys. `EXCHANGE_RATE_API_KEY` comes from ExchangeRate-API. `SERVICE_AUTH_KEY` is a secret you make up, which callers send as the Bearer token.

    ```console
    $env:EXCHANGE_RATE_API_KEY = "your_exchange_rate_api_key" # pragma: allowlist secret
    $env:SERVICE_AUTH_KEY = "your_service_auth_key" # pragma: allowlist secret
    ```

    These last until you close the terminal. To keep them, put both in a git-ignored `.env` file in the project root instead. See [Runtime configuration](./AGENTS.md#runtime-configuration).

## Run and test

With the virtual environment active, from the repository root:

1. Run the API:

    ```console
    flask --app plugin run
    ```

2. Open http://127.0.0.1:5000/ in a browser. You should see `Health Check: Your exchange rate API plugin is working`.

3. Run the automated tests in a second terminal (activate the virtual environment there too):

    ```console
    python -m pytest -q
    ```

## Architecture Overview

1. A Flask web-based API receives client requests.
2. For protected endpoints, the API first checks that `EXCHANGE_RATE_API_KEY` is configured (500 if not), then validates the Bearer token (401 if missing or wrong).
3. The service calls ExchangeRate-API as an upstream provider.
4. The service returns the ZAR exchange rate value as plain text.

### Why plain-text responses?

For this POC, returning a plain text value keeps the API simple for GPT Actions and quick manual tests.

## API Surface

- `GET /` health check endpoint.
- `GET /GBPRate` returns latest GBP to ZAR exchange rate (requires Bearer token).
- `GET /USDRate` returns latest USD to ZAR exchange rate (requires Bearer token).

## Authentication Design

The `/GBPRate` and `/USDRate` endpoints use HTTP Bearer token authentication.

- This is a deliberate security design for testing how GPT Actions and OCS custom actions (configured through [Authentication Providers](https://docs.openchatstudio.com/concepts/team/authentication_providers/)) handle security.
- GPT Actions can work with this pattern when configured via OpenAPI.
- `SERVICE_AUTH_KEY` is loaded from environment variables, not hardcoded secrets.

Request example:

```http
GET /GBPRate
Authorization: Bearer <SERVICE_AUTH_KEY>
```

### Error responses

All responses are plain text. The protected endpoints (`/GBPRate`, `/USDRate`) can return:

| Status | When | Message |
|---|---|---|
| 200 | Success | The ZAR rate, e.g. `23.87` |
| 401 | `Authorization` header is missing or the Bearer token doesn't match `SERVICE_AUTH_KEY` | The authorization header is missing a Bearer token key or doesn't match the required key. |
| 500 | `EXCHANGE_RATE_API_KEY` is not set | Missing EXCHANGE_RATE_API_KEY environment variable. |
| 500 | `SERVICE_AUTH_KEY` is not set | Missing SERVICE_AUTH_KEY environment variable. |
| 502 | Upstream provider unreachable, or returned invalid JSON or a payload without `conversion_rates` / `ZAR` | `Failed to reach the exchange rate API.` or `Unexpected response from the exchange rate API: <detail>` |
| 504 | Upstream provider didn't respond within 10 seconds | The exchange rate API request timed out. Please try again later. |

## OpenAPI Contract

`openapi.yaml` defines the API using OpenAPI 3.1.0, including:

- server URL
- endpoint operations
- response formats
- Bearer token security scheme (`type: http`, `scheme: bearer`)

This makes the API easier to integrate with GPT Actions, OCS custom actions and tooling such as Postman.

> **Note:** the `servers` URL is hardcoded to the author's deployment. See [AGENTS.md](./AGENTS.md#gotchas).

## Testing Strategy

See [README for testing](./tests/README.md) including all the testing options.

## Ideas for improvements to POC

- Return structured JSON responses with metadata and timestamp.
- Add retry handling to upstream provider calls (a 10-second timeout is already in place and returns a 504 on expiry).
- Add logging and monitoring for failure visibility.
- Move from single shared token to a stronger auth strategy when scaling.
