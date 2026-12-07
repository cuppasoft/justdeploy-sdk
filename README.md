# JustDeploy SDK

Official server-side SDKs for [JustDeploy](https://www.justdeploy.ai).

> SDK `0.2.5` · [npm release](https://www.npmjs.com/package/@justdeploy/sdk/v/0.2.5) · [PyPI release](https://pypi.org/project/justdeploy-sdk/0.2.5/)
>
> The current release is supported in Production, including bound query values and browser-direct upload preparation. Local applications use Credential environment variables; deployed web, API, and cron applications can use automatic identity. Development remains limited to Playground.

## Supported runtimes

| Language              | Runtime                     | Package                                    |
| --------------------- | --------------------------- | ------------------------------------------ |
| JavaScript/TypeScript | Node.js 22, 24 and 26        | npm `@justdeploy/sdk`                      |
| Python                | CPython 3.12, 3.13 and 3.14 | PyPI `justdeploy-sdk`, import `justdeploy` |

Both packages cover Database, Storage, and Mail. They are for server applications only; Browser, Edge Runtime, Deno, Bun, Java, Go, and Rust are not supported. There is no JustDeploy CLI, separate SDK login, configuration file, proxy, or generic raw API client.

## Install

```bash
npm install @justdeploy/sdk@0.2.5
```

```bash
python -m pip install justdeploy-sdk==0.2.5
```

To upgrade an existing app, update its dependency declaration and any lockfile to `0.2.5`, then deploy that source. The server continues to support previous SDK versions.

## Use your connected AI for setup

Connect your desktop AI from **AI Plugin** in [Console](https://console.justdeploy.ai/console/mcp).
Choose Codex or Claude, follow the desktop app’s connection steps, and sign in to
JustDeploy to approve access. Then ask your AI to prepare the database, file storage,
or email your app needs. [Plugin setup and recovery](https://www.justdeploy.ai/docs/mcp)
contains the current steps; no deployment guide or personal token needs to be copied.

The Plugin lets your AI manage JustDeploy, including project custom domains.
Registering a project address and changing its DNS records are separate actions.
Your AI can manage DNS records for domains purchased through JustDeploy in both
environments. This SDK lets your **application** work with its data.
Give your app the resource IDs your AI selected through server environment
variables, and keep the file and mail IDs returned by its requests. Never put your
personal Plugin token or OAuth session in the app.

## External API scope

The External API is the public REST API that the SDK calls from your app. It provides the six operations below in Development and Production. Your connected AI uses MCP for setup and resource management.

| Operation | Node.js | Python |
| --- | --- | --- |
| Query or change database rows | `databases.query` | `databases.query` |
| Prepare a file upload | `storages.createUploadUrl`, or `upload` for server bytes | `storages.create_upload_url`, or `upload` for server bytes |
| Read or download a file | `storages.getFile`, `download` | `storages.get_file`, `download` |
| Delete a file | `storages.deleteFile` | `storages.delete_file` |
| Send an email | `mail.send` | `mail.send` |
| Read one email’s status | `mail.get` | `mail.get` |

Authentication exchanges and the signed file transfer are separate from these six
resource operations. In **Development and Production**, SDK resource-list and
table-management methods return `403`; use MCP to find resource IDs and manage
the schema.
Both environments use the same SDK package. The API checks permissions for each request.

See [External API documentation](https://www.justdeploy.ai/docs/api) for the current
HTTP contract and [MCP reference](https://www.justdeploy.ai/docs/mcp) for AI management.

## Quick start

For local development, use a Credential from the [Production Console](https://console.justdeploy.ai) and resource IDs from that same organization:

```bash
export JUSTDEPLOY_ACCESS_KEY="<access-key>"
export JUSTDEPLOY_SECRET_KEY="<secret-key>"
export JUSTDEPLOY_ORGANIZATION_ID="<organization-uid>"
```

Set `JUSTDEPLOY_ORGANIZATION_ID` to the UID of the organization that owns the Credential to route token requests to its region. Keep the Access Key and Secret Key out of source code and deployment bundles. The SDK itself does not read `.env` files.

In a deployed JustDeploy application, use the same argument-free client to authenticate with the deployment identity that JustDeploy places in the image. This works in Production and the Development Playground. A local client always uses Production; Development Credentials cannot authenticate there.

```ts
import { JustDeploy } from '@justdeploy/sdk';

const justdeploy = new JustDeploy();
const result = await justdeploy.databases.query('your-database-id',
  'SELECT * FROM orders WHERE customer = ?', { params: ['Ada'] });
```

```python
from justdeploy import JustDeploy

with JustDeploy() as justdeploy:
    result = justdeploy.databases.query("your-database-id",
        "SELECT * FROM orders WHERE customer = ?", params=["Ada"])
```

See the language guides for the complete small API:

- [JavaScript and TypeScript](javascript/README.md)
- [Python](python/README.md)
- [Runnable examples](examples/README.md)

## Authentication behavior

The client has no configuration arguments and follows one fixed order:

1. If both Credential environment variables exist, exchange them through `POST /auth/credential` for a 10-minute session.
2. Otherwise, use `/opt/justdeploy/identity.json`, which JustDeploy adds during deployment.
3. If neither source exists, stop with a clear authentication error.

One missing or empty Credential variable is an error. A rejected Credential never falls back to the deployment identity. The identity path signs `POST /auth/build` to obtain the same 10-minute session; it does not use AWS STS or cloud-specific credentials. Sessions stay in memory. A request made within three minutes of expiry refreshes the session, and concurrent requests on the same client share that exchange. There is no background refresh loop.

The identity file's `apiBaseUrl` selects the deployment's API origin even when Credential environment variables take priority. Without an identity file, the client always uses `https://api.justdeploy.net`. There is no API URL override or constructor Credential argument, and the SDK does not load `.env` files.

For automatic authentication, the SDK sends the organization UID from the deployment identity in `X-JustDeploy-Organization`. For manual authentication, it sends the UID from `JUSTDEPLOY_ORGANIZATION_ID` when provided. This lets the API issue the session in the organization's region. Existing deployment identities and manual setups without an organization UID use the compatibility path.

A deployed application may keep explicit Credential environment variables; the SDK will continue to use them. JustDeploy CI/CD does not remove them or block the build. When it confirms that an application uses this SDK and directly supplies a Credential, build feedback recommends the simpler automatic deployment identity without exposing the Credential value.

Credentials and deployment identities are organization-scoped rather than isolated to one project. The six application operations above are the direct-call boundary in Production and Development. Other Development organizations outside Playground are not enabled for SDK authentication. Authentication alone does not grant MCP-only management access.

## Request behavior

- Authentication is attached only to SDK-created JustDeploy API requests. Other hosts and presigned Storage upload/download requests never receive the Credential, session token, or SDK header.
- Authentication exchanges have a 10-second timeout; ordinary JustDeploy API requests have a 30-second timeout. Node.js accepts `AbortSignal`, and Python async calls use normal task cancellation.
- Authentication and API errors preserve valid JSON diagnostics, falling back to the response headers when fields are missing or invalid. Language-specific field names are in the language guides. A retry delay never triggers a retry by itself.
- After a 401, only a GET may refresh the session and repeat once. Database queries, Mail sends, and file mutations are never automatically repeated.
- File transfers stream without collecting the entire file in memory. A transfer that has started is not interrupted just because the session expires. For stream inputs, provide the exact byte count as described in the language guides.
- A successful upload returns the transferred `size`. Once PUT succeeds, the file can be read without waiting for `active`; metadata may still be `pending`. Before PUT succeeds, `pending` alone does not prove bytes exist. Read again only if final metadata is needed. Failed or canceled uploads try to remove the pending file record. Cleanup failure does not replace the safe SDK transfer error or cancellation; exceptions from the byte source are not returned unchanged.
- A successful delete accepts the deletion. GET/list metadata may update later; an immediate stale read does not make the delete a failure. For cleanup verification, recheck the same ID after a short delay.
- Mail uses SDK input `sender`; REST input and response records use `from`. A retry of one operation uses the same idempotency key and content; a new password reset needs a new key. The same key with changed content is rejected with 409. `delivered` means recipient-server acceptance, not inbox placement.

Before calling `mail.send`, ask your connected AI to register the sending domain, add the three DKIM CNAME records in a separate DNS step, and confirm that the domain is verified. Use the Domains tools for JustDeploy-managed DNS, or add the records at your DNS provider. [Email setup](https://www.justdeploy.ai/docs/email)

Mail is sent through Amazon SES. Keep the published DKIM CNAME records while using JustDeploy Mail. The default envelope sender uses an amazonses.com domain; adding SPF to the visible From domain does not change that path. HTML mail includes an open-tracking image with no per-message off option. `openedAt` can be affected by image blocking and preloading, so it is not proof that a person read the message.

Authentication and API deadlines are separate, not a single 30-second total-call budget. An app deadline must account for both. Node.js request signals do not cancel the shared authentication exchange, and cancellation never proves a server write was rolled back. Do not remove all deadlines or automatically retry writes to hide a timeout.

Language-specific errors and streaming examples are in the [Node.js](javascript/README.md) and [Python](python/README.md) guides. Do not log authentication values, signatures, SQL, or file contents.

## Development

JavaScript and TypeScript:

```bash
cd javascript
npm ci --no-audit
npm audit --audit-level=high
npm run typecheck
npm test
npm run pack:check
```

Python:

```bash
cd python
uv sync --all-groups --frozen
uv run ruff format --check . ../examples/python ../examples/playground/python-cron
uv run ruff check . ../examples/python ../examples/playground/python-cron
uv run mypy src tests ../examples/python ../examples/playground/python-cron
uv run pytest
uv run pip-audit
uv build
```

The [CI workflow](.github/workflows/ci.yml) owns runtime matrices and audit retry limits. Security findings and unavailable audits block publishing; a timeout is not a clean result. Release gates are in the [release checklist](docs/release-checklist.md).

See [CONTRIBUTING.md](CONTRIBUTING.md) before changing both language surfaces, and report security issues through [SECURITY.md](SECURITY.md).

## Publishing (operator only)

Publishing requires explicit approval and the [release checklist](docs/release-checklist.md). Use the manually dispatched [Publish SDK workflow](https://github.com/cuppasoft/justdeploy-sdk/actions/workflows/publish.yml) on `main`. A push, tag, pull request, or GitHub release never publishes a package. This workflow does not deploy the JustDeploy server.

The one-time registry setup authorizes only `cuppasoft/justdeploy-sdk` → `publish.yml` as a Trusted Publisher, with no GitHub environment name. On npm, allow direct `npm publish`, not just staged publishing. Keep account two-factor authentication enabled. Do not add `NPM_TOKEN`, `PYPI_API_TOKEN`, or registry login commands to GitHub Actions.

After updating both package versions and committing the reviewed source:

```bash
# Test and build only; this is also the workflow's default.
gh workflow run publish.yml --repo cuppasoft/justdeploy-sdk --ref main \
  -f version=<version> -F publish=false

# Only after publication approval, with the same reviewed main commit:
gh workflow run publish.yml --repo cuppasoft/justdeploy-sdk --ref main \
  -f version=<version> -F publish=true
```

The workflow checks all six supported runtimes, validates versions and package contents, and keeps the three archives plus their SHA-256 checksums as a release artifact. The publishing jobs use those exact archives and authenticate through GitHub; no registry token or routine browser confirmation is needed. A final check downloads all three public files without authentication and compares their checksums.

After a partial failure, inspect what is already public and rerun only the failed jobs. Do not overwrite or delete an existing version, or restart a successful npm publish. If a published release has a defect, obtain approval to deprecate it on npm or yank it on PyPI, then publish a new patch version. After both registries pass verification, clean-install by public package name, then update this README, example pins, and the served guides and web documentation for the approved stages together.

## License

Apache License 2.0. See [LICENSE](LICENSE).
