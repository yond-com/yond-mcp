# Yond MCP server — private jet charter prices

[Yond](https://www.yond.com) prices a private jet trip on about 4,900 real charter aircraft — flight time with winds and airspace detours, positioning from where each aircraft is parked, fees, taxes, crew and holiday peaks — and returns the realistic price range by aircraft class. This repository describes Yond's **remote MCP server**, which puts that engine into ChatGPT, Claude, Gemini, Cursor and any other Model Context Protocol client. The server itself runs on Yond's infrastructure; there is nothing to install.

- **URL:** `https://www.yond.com/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Authentication:** none — free, read-only
- **Docs:** https://www.yond.com/developers/

## Add it to your client

| Client | How |
|---|---|
| Claude (claude.ai, Desktop, mobile) | Settings → Connectors → Add custom connector → `https://www.yond.com/mcp` |
| Claude Code | `claude mcp add --transport http yond https://www.yond.com/mcp` |
| ChatGPT | Settings → Apps & Connectors → Advanced → Developer mode → Create → URL above, no authentication |
| Gemini app | Settings → Connected apps → Custom apps → URL above |
| Gemini CLI | `gemini extensions install https://github.com/yond-com/yond-mcp` or `gemini mcp add --transport http yond https://www.yond.com/mcp` |
| Cursor, VS Code, Windsurf, others | `{ "mcpServers": { "yond": { "url": "https://www.yond.com/mcp" } } }` |

Then ask, for example: *"How much is a private jet from Teterboro to Aspen on February 12 for six people?"* or *"Compare a light jet and a midsize jet from Nice to Paris Le Bourget, round trip next weekend."*

## Tools

### `estimate_private_jet_price`

Prices a one-way or round trip by aircraft class — very light jet, turboprop, light, midsize, super-midsize, large, ultra-long-range jet, bizliner — with the price range in US dollars (taxes and fees included), flight time, fuel stops, example models and a link to the full estimate on yond.com.

| Parameter | Required | Description |
|---|---|---|
| `from` | yes | Departure airport: ICAO or IATA code (`KTEB`, `TEB`) or a city or airport name in English (`Teterboro`, `Nice`) |
| `to` | yes | Arrival airport, same forms |
| `date` | no | `YYYY-MM-DD`, today up to a year ahead; default six weeks out |
| `time` | no | Local departure time `HH:MM`, default `10:00` |
| `return_date` | no | Return date for a round trip |
| `return_time` | no | Local return time, default `10:00` |
| `passengers` | no | 1–19, default 2 |

### `search_airports`

Finds airports by city, name or code (`aspen`, `new york`, `le bourget`, `LHR`), business-aviation airports of a metro area first.

| Parameter | Required | Description |
|---|---|---|
| `query` | yes | At least 2 characters |
| `limit` | no | 1–20, default 8 |

Both tools are read-only (`readOnlyHint: true`): they never book, send or change anything.

### Estimate card

In hosts that render MCP Apps (Claude) or ChatGPT apps, the estimate also comes as an interactive card: the route, a row per aircraft class with its price range, and buttons to request the flight on Yond or open the full estimate (cost scenarios and route map). Other clients get the same estimate as text. The card is self-contained and loads nothing from the network.

## Example

```
estimate_private_jet_price { "from": "Teterboro", "to": "Aspen", "date": "2027-02-12", "passengers": 6 }

- Super-midsize jet: $27,000–$47,100, about 3.83 h flying (520 aircraft priced; e.g. Cessna Citation X, Bombardier Challenger 350)
- Light jet: $28,500–$40,800, about 4.33 h flying (590 aircraft priced)
- Large jet: $39,000–$59,300, about 4.17 h flying (463 aircraft priced)
…
Details and cost scenarios: https://www.yond.com/estimate/KTEB/KASE/2027-02-12/6/
```

## REST API

The same estimate without MCP: `GET https://www.yond.com/api/v1/estimate?from=TEB&to=ASE&date=2027-02-12&pax=6` ([OpenAPI](https://www.yond.com/api/v1/openapi.json)).

## Terms and privacy

Figures are estimates, not offers or quotes; final prices come from charter brokers and operators. Yond (Private Jet Rental and Charter Marketplace LLC) is an information and referral service, not an air carrier or a charter broker. Please link to www.yond.com when you show the figures. Each search (airports, dates, passengers, the price range returned and the country of the request) is kept without being linked to any account — see the [privacy policy](https://www.yond.com/privacy-policy/). Support: https://www.yond.com/contact/

The files in this repository are under the MIT license.
