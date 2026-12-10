# @pipeworx/faa-enplanements

Passenger boardings (enplanements) at U.S. commercial service airports by calendar year, from the FAA Office of Airports: the U.S. total, one airport's count with its rank and hub type, and ranked lists by state or hub type.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 3605+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `faa_enplanements_us_total(year?, from_year?, to_year?)` — total U.S. boardings at commercial service airports for a calendar year or a run of years (2012 onward, up to 14 per call), with the number of airports counted, the prior-year total and percent change, and the split by hub type. Answers "total US commercial enplanements in 2025".
- `faa_enplanements_airport(airport, year?)` — one airport by FAA location identifier (`ATL`), ICAO code (`KATL`) or words from its name or city: rank, hub type, service level, boardings, prior-year boardings and percent change. Answers "how many passengers boarded at Denver in 2024".
- `faa_enplanements_rankings(year?, state?, hub?, limit?)` — airports ranked by boardings, filtered by state and hub type. Answers "busiest airports in Texas by passengers".

Every tool defaults to the latest published calendar year.

## Auth

Keyless.

## Data sources

- Federal Aviation Administration (FAA), Office of Airports — Passenger Boarding (Enplanement) Data for U.S. Airports, commercial service airports. One list per calendar year; the publisher issues preliminary figures around the middle of the following year and final figures a few months later, and each answer carries the date the publisher last changed that year's data.

## Reading the numbers

- **Scope.** A commercial service airport is a publicly owned airport with scheduled passenger service and at least 2,500 boardings in the calendar year. Airports under that line are not on the list, so a missing airport is "not on the list", not zero, and the U.S. total leaves their boardings out.
- **The U.S. total is a sum.** The publisher prints no national total line for this list; its footer rows are airport counts. The total returned is the sum of the listed airports, and the publisher's own airport counts come back as `publisher_counts` so the number of airports summed can be checked against them.
- **Two prior-year totals can differ.** Each year's list prints the prior year's boardings beside each airport. Summing those gives the prior-year total *for this year's airports*, which is the basis of `change_from_prior_year_pct`. The prior year's own list has a slightly different set of airports and so a slightly different total (2024: 982,604,990 on its own list; 982,666,321 for the airports on the 2025 list).
- **Hub types** are the publisher's: large (1% or more of U.S. boardings), medium (0.25% to 1%), small (0.05% to 0.25%), nonhub (under 0.05% but over 10,000), and nonprimary commercial service (2,500 to 10,000).

## Notes for maintainers

- The publisher's bot filter answers 403 to any User-Agent containing a URL scheme (`https://`). The pack sends a product token with a bare host instead. Measured 2026-12-10.
- Years before 2012 are published as several differently shaped lists (primary and nonprimary apart) and are not read.
- The tool refuses to answer if the list the publisher links for a year turns out to hold a different year.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "faa-enplanements": {
      "url": "https://gateway.pipeworx.io/faa-enplanements/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/faa-enplanements/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/faa-enplanements/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/faa-enplanements/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 3605+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/faa_enplanements_us_total \
  -H 'Content-Type: application/json' \
  -d '{"from_year":2024,"to_year":2025}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/faa_enplanements_us_total`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-faa-enplanements` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/faa-enplanements/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "faa-enplanements": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-faa-enplanements"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Faa Enplanements data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
