# fli — Google Flights CLI

> `fli` is a CLI tool for searching flights using Google Flights data.
> Package: [`flights`](https://github.com/punitarani/fli) (v0.9.0)
> Binary: `/Users/keita/.local/bin/fli`

## Installation

```bash
pipx install flights
# or
uv tool install flights
```

Also installs `fli-mcp` and `fli-mcp-http` (MCP server variants for agent/LLM integration).

## Commands

### `fli flights` — Search flights on a specific date

```bash
fli flights ORIGIN DESTINATION DATE [options]
```

**Arguments:**
| Arg | Description |
|-----|-------------|
| `ORIGIN` | Departure airport IATA code (e.g., NBO, CDG, JFK) |
| `DESTINATION` | Arrival airport IATA code |
| `DATE` | Travel date (YYYY-MM-DD) |

**Options:**
| Flag | Description |
|------|-------------|
| `-r, --return` | Return date (YYYY-MM-DD) — makes it round-trip |
| `-t, --time` | Departure time window in 24h format (e.g., `6-20`) |
| `-a, --airlines` | Filter by airline IATA codes (e.g., `BA KL`) |
| `-c, --class` | Cabin class: `ECONOMY`, `PREMIUM_ECONOMY`, `BUSINESS`, `FIRST` |
| `-s, --stops` | Max stops: `ANY`, `0` (non-stop), `1`, `2+` |
| `-o, --sort` | Sort by: `TOP_FLIGHTS`, `BEST`, `CHEAPEST`, `DEPARTURE_TIME`, `ARRIVAL_TIME`, `DURATION`, `EMISSIONS` |
| `-e, --exclude-basic` | Exclude basic economy fares |
| `-l, --layover` | Restrict layover airports (e.g., `-l DXB -l AUH`) |
| `--emissions` | Filter by emissions: `ALL`, `LESS` |
| `-b, --bags` | Number of checked bags to include (0-2) |
| `--carry-on` | Include carry-on bag fee in price |
| `--all / --no-all` | Show all vs curated (~30) results |
| `--format` | Output: `text` or `json` |
| `--timeout` | Configurable HTTP request timeout (v0.9.0+) |

**Examples:**
```bash
fli flights NBO CDG 2026-06-19 --sort CHEAPEST
fli flights NBO CDG 2026-06-19 -r 2026-07-02 --stops 0 --sort CHEAPEST
fli flights JFK LHR 2025-10-25 --airlines BA KL --stops NON_STOP --format json
fli flights JFK LAX 2025-10-25 --bags 1 --carry-on
fli flights JFK LAX 2025-10-25 --emissions LESS
fli flights JFK LAX 2025-10-25 --exclude-basic
```

### `fli dates` — Find cheapest dates

```bash
fli dates ORIGIN DESTINATION [options]
```

**Options:**
| Flag | Description |
|------|-------------|
| `--from` | Start date (default: today) |
| `--to` | End date (default: 60 days from today) |
| `-d, --duration` | Trip duration in days (default: 3) |
| `-R, --round` | Search for round-trip |
| `-s, --stops` | Max stops |
| `-c, --class` | Cabin class |
| `--sort` | Sort by price |
| `-mon/tue/wed/thu/fri/sat/sun` | Include specific days of week |
| `-t, --time` | Departure time window |

**Examples:**
```bash
fli dates NBO CDG --from 2026-06-19 --to 2026-06-25 --duration 14 --round --sort
fli dates LAX MIA --class BUSINESS --stops NON_STOP --friday
```

## Tips & Knowledge

1. **Run directly in terminal** — not via subagents/delegates. `fli` needs 15-30s per query and can timeout in agent sandboxes (exit 143).
2. **`fli dates` is fast** (~5s), good for price overview before drilling into specific flights.
3. **`fli flights` is slower** (~15-30s), gives full details.
4. **Currency**: defaults to EUR. Set `--currency USD` or via env var in v0.8.3+.
5. **JSON output** for programmatic use: `--format json | jq '.'`
6. **MCP available**: `fli-mcp` / `fli-mcp-http` for agent/LLM tool integration.
7. **Timeout config** in v0.9.0+: pass `--timeout 60` for longer searches.

## Changelog (v0.8.2 → v0.9.0)

| Version | Date | Key Changes |
|---------|------|-------------|
| **v0.9.0** | 2026-05-21 | Full Google Flights API parity, configurable timeout, typed error handling, premium cabin fixes, MCP HTTP improvements |
| **v0.8.5** | 2026-05-12 | Multi-city search, airport search, basic economy filter, airline code in leg details, multi-origin MCP |
| **v0.8.4** | 2026-04-07 | Docker MCP HTTP server |
| **v0.8.3** | 2026-04-07 | Configurable currency, FastMCP upgrade, optional MCP deps |
| **v0.8.2** | 2026-04-03 | (previously installed) |

## Real Search: NBO → CDG Example

Search results for cheapest round-trip Nairobi → Paris (June 2026):

| Depart | Return | Price | Details |
|--------|--------|-------|---------|
| Fri Jun 19 | Thu Jul 2 | €824 | 1 stop (Abu Dhabi via Etihad) |
| Tue Jun 23 | Mon Jul 6 | €1,016 | Non-stop (Kenya Airways) |
| Mon Jun 22 | Mon Jul 6 | €807 est. | Best price window |

[Source: `fli dates NBO CDG --from 2026-06-19 --to 2026-06-25 --duration 13 --round --sort`]
