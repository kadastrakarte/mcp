# Kadastra Karte MCP server

Real estate data for Latvia in Claude, ChatGPT, Grok and other AI apps, from [kadastrakarte.lv](https://kadastrakarte.lv).

**Server address:** `https://kadastrakarte.lv/mcp` (remote, Streamable HTTP, OAuth sign-in)

This repository holds the documentation and registry metadata. We host the server, so there is nothing to install. The service is new and in test mode: limits may change.

## Connect

You need a free [kadastrakarte.lv account](https://kadastrakarte.lv/ienakt). The app opens our sign-in page the first time you connect.

**Claude (web and desktop):** open [Connectors](https://claude.ai/customize/connectors) → Add custom connector → paste the address.

**Claude Code:**

```bash
claude mcp add --transport http kadastrakarte https://kadastrakarte.lv/mcp
```

Then run `/mcp` and sign in.

**VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "kadastrakarte": { "type": "http", "url": "https://kadastrakarte.lv/mcp" }
  }
}
```

**ChatGPT, Grok and other apps:** see the [setup guide](https://kadastrakarte.lv/mcp).

## Tools

All tools are read-only.

| Tool | What it does |
| --- | --- |
| `atrast_ipasumu` | Finds a property by address or cadastre code. First step for most questions |
| `tirgus_apkaime` | Market overview for a neighbourhood, town or municipality: asking prices, rents and registered sales |
| `ipasuma_dati` | Cadastre facts: area, year built, floors, use, cadastral value, encumbrances |
| `dzivoklu_saraksts` | All apartments in a building with floor, area and last sale |
| `darijumi` | Registered sales for a building, apartment or plot |
| `cik_maksa` | Statistical price estimate with a range. Not a professional valuation |
| `sludinajumi_tagad` | Active sale and rent listings and auctions, with links |
| `ires_dati` | Asking rents by room count and year, compared with the area |
| `riski_un_apgrutinajumi` | Noise, flooding, pollution, protected areas, power lines, zoning, encumbrances |
| `komunalie_paradi` | Whether a building in Riga is on the public debtor lists for heating and water |
| `oficialie_pazinojumi` | Official gazette notices and auctions |
| `limiti` | What is left of today's limits |

## Try asking

- What have apartments at Stabu iela 45, Riga sold for, and what are the risks at this address?
- What is the typical asking rent for a two-room apartment in Purvciems, Riga?
- Does the building at Stabu iela 45 in Riga have heating or water debts?
- What is this apartment worth, and how many comparable sales is that based on?
- Compare these three addresses: price, year built, risks and debts.

## Limits

A free account gets 25 properties and 50 searches a day, and 200 properties a month. New accounts get 10 properties a day in the first week. A plot of land with its buildings and apartments counts once a day. [Plans](https://kadastrakarte.lv/cenas)

## Data

Sources include the State Land Service (VZD), listing portals and other public registers. Names of property owners are never provided. Always check whether a price is a registered sale, an asking price or an estimate.

[Privacy policy](https://kadastrakarte.lv/privatuma-politika.html) · [Terms](https://kadastrakarte.lv/lietosanas-noteikumi.html) · info@kadastrakarte.lv
