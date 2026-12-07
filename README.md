# Helium Trades MCP server

Options research for AI assistants. A remote [Model Context Protocol](https://modelcontextprotocol.io) server that answers questions about options pricing, volatility and the odds a contract expires in the money.

Endpoint: `https://heliumtrades.com/mcp` (streamable HTTP)

## What it does

- **Price a contract.** Give it a ticker, strike, expiration and call or put, and it returns the premium and the risk-neutral probability of expiring in the money.
- **Rank volatility trades.** Screens short-volatility and long-volatility setups across about 5,000 assets and sorts them by how favorable the options look against the underlying.
- **Read the news with bias attached.** Returns coverage of a ticker along with per-source bias scores, so a summary does not quietly inherit one outlet's framing.

Fifty queries are free without an account.

## Connect

Claude Desktop, Claude Code, Cursor, Windsurf and any other MCP client can point at the remote endpoint directly.

```json
{
  "mcpServers": {
    "helium": {
      "url": "https://heliumtrades.com/mcp"
    }
  }
}
```

For clients that only speak stdio, use the `mcp-remote` bridge:

```bash
npx mcp-remote https://heliumtrades.com/mcp
```

## Example

Ask:

> What are the odds a SPY 600 put expiring next Friday finishes in the money?

The server returns a price, the probability of expiring in the money, and the implied volatility it used. From there you can compare it against the quoted premium and judge whether the option is cheap or rich.

## Why probability, not just price

A premium alone does not tell you whether a trade is worth taking. Two options can cost the same and have very different chances of expiring worthless. Helium returns the probability next to the price so the comparison is explicit.

## Links

- Site: https://heliumtrades.com
- MCP overview and query examples: https://heliumtrades.com/mcp-page/
- Coverage: ratio spreads, volatility trading, options pricing, news bias

## Status

Actively developed. Version 1.27.0. The server is hosted; there is no local build.

## License

MIT
