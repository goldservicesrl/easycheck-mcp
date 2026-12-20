# EasyCheck România MCP Server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for
[EasyCheck](https://easycheck.ro), the management app for hotel-regime hosts in
Romania: guest registration forms, self check-in, invoicing including
RO e-Factura, and a channel manager for Booking.com, Airbnb, Expedia, Vrbo and
Travelminit.

Full documentation: https://easycheck.ro/docs/mcp

## Connect

- **Endpoint:** `https://easycheck.ro/mcp` (Streamable HTTP)
- **Authentication:** OAuth 2.0 (dynamic client registration, PKCE) or a
  per-account Bearer token generated in EasyCheck under
  Settings > AI Assistant
- **Access:** EasyCheck Pro subscribers in Romania, scoped to your own account

```json
{
  "mcpServers": {
    "easycheck": {
      "type": "http",
      "url": "https://easycheck.ro/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

## Tools

Read-only: `azi` (today's arrivals, departures, guests in house, alerts),
`proprietati`, `rezervari`, `sarcini`, `facturi_de_emis`, `facturi`,
`statistici`, `preturi`, `conversatii`, `conversatie`.

Actions, always in two steps with an explicit user confirmation after a
summary: `creeaza_sarcina`, `trimite_link_checkin`, `blocheaza_nopti`,
`deblocheaza_nopti`, `emite_factura`, `trimite_efactura`, `raspunde_mesaj`,
`seteaza_pret`.

## Registry

Published in the official MCP Registry as `ro.easycheck/easycheck` and listed
in the Claude Connectors Directory as EasyCheck România.

## Support

contact@easycheck.ro · https://easycheck.ro

## License

MIT, see [LICENSE](LICENSE). The license covers only the documentation and manifest files in
this repository, not the EasyCheck product or its source code.
