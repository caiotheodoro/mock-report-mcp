<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/mark-dark.svg">
    <img src="docs/assets/mark-light.svg" alt="" width="54" height="72" align="absmiddle">
  </picture>
  &nbsp;mock-report-mcp
</h1>

<p align="center"><strong>Three fake report tools over MCP. Nothing is sent.</strong></p>

<p align="center"><a href="#run"><strong>Run</strong></a> · <a href="#tools">Tools</a> · <a href="#demo-only">Demo only</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
    <img src="docs/assets/hero-light.svg" alt="One dashed outline, the sign for this mock server, holds three shapes in a row, joined by thin arrows. A thin outlined page is the draft that draft_report writes. A pale disc with an equals sign is the check in publish_report: the sha256 must match. A second page with a solid seal is what get_report_status reads once the report is published." width="880">
  </picture>
</p>

Demo-only MCP server (**streamable HTTP**) for a TrueFoundry Agent Gateway governance demo:
an agent drafts a report as usual, and the final **publish** is gated by MCP Tool Approval so
a human reviewer opens the file link, reads it, and approves or denies.

Tools: `draft_report` (ungated, writes `reports/<id>.html`, returns url + sha256 + summary),
`publish_report` (gated; refuses if the file's sha256 no longer matches the reviewed one),
`get_report_status`. The process also serves `GET /reports/<id>.html` as a stand-in for S3.

**No real data.** Numbers come from a fixed fake ledger.

The approval runs in the gateway, not here. The one check this server makes itself is the sha256 comparison in `publish_report`.

## Tools

| Tool | Arguments | What it does |
|---|---|---|
| `draft_report` | `period`, `audience` | Renders the HTML report, writes it to `reports/` and returns JSON with `report_id`, `url`, `storage`, `sha256`, `revision` and `summary`. |
| `publish_report` | `report_id`, `url`, `sha256`, `summary` | Hashes the stored report again. If the hash equals `sha256`, it writes `reports/<id>.published.json` and returns a published message. If not, it returns a refusal as an error. |
| `get_report_status` | `report_id` | Returns `status`, which is `draft` or `published`, with `sha256` and `url`. A published report also carries `published_at`. |

Every argument is a string. `url` must be a valid URL and `sha256` must be 64 characters long. The server does not use `summary`; it is the line the reviewer sees in the approval request. `publish_report` and `get_report_status` return an error for an unknown `report_id`.

Each `draft_report` call gets a new `report_id` and a new file. `revision` counts the drafts made for that `period` since the process started. The report lists three seeded accounts: `ACC-1001` at 500000, `ACC-2044` at 125000 and `ACC-3090` at 82000.

## Run

Install the two dependencies with `npm install`, then start the server:

```
REPORT_DESK_SECRET=<secret> PUBLIC_URL=https://<tunnel-host> PORT=4848 node src/index.js
```

All three variables are optional. `PORT` defaults to 4848. `PUBLIC_URL` is the base of the links the tools return and defaults to localhost on that port. Without `REPORT_DESK_SECRET`, `/mcp` accepts any caller.

Register `https://<tunnel-host>/mcp` in MCP Gateway as a remote (streamable HTTP) server with
Header Auth `x-report-desk-secret`.

The server speaks MCP over streamable HTTP at `/mcp` and keeps no session: every request gets a fresh server and transport. `REPORT_DESK_SECRET_HEADER` changes the header name. `/healthz` answers `{"ok":true}`.

Set `TFY_API_KEY` (a TrueFoundry virtual-account key with Mlf Project Editor on the ML repo),
`TFY_HOST` and `TFY_ML_REPO` to store drafts as **TrueFoundry artifact versions** in the
tenant's own blob storage instead of the local `reports/` folder. `draft_report` then returns
a signed S3 read URL (1 hour) and a `storage` block with the artifact FQN, and
`publish_report` re-reads the stored object to verify the sha256. Finalized versions are
read-only through the platform API.

The local copy in `reports/` is still written in this mode. `TFY_ML_REPO` defaults to `default`. Set `TFY_HOST` whenever you set `TFY_API_KEY`: the default host in `src/index.js` is the demo tenant, not yours.

## Demo only

- No real data. The three seeded balances are made up.
- `publish_report` writes a JSON record and returns a message. It sends nothing.
- The server cannot tell whether anyone approved a call. Called without a gateway, `publish_report` checks the hash and nothing else. The approval policy is configured in TrueFoundry and is not in this repo.
- The server never rewrites a draft. The hash check fails only when the stored file changed some other way or the caller sent a different hash.
- `GET /reports/<id>.html` needs no secret. Anyone who can reach the port and knows the id can read a draft.
- `get_report_status` reads the local copy in `reports/`, even when the draft is stored in TrueFoundry.
- Drafts and publish records are files in `reports/`, which git ignores. The revision counter lives in memory, so a restart resets it.
- There are no tests in this repo.
