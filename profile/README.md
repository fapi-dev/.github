<p align="center">
  <img src="https://raw.githubusercontent.com/fapi-dev/.github/main/profile/assets/banner.png" alt="FAPI" width="320">
</p>

# FAPI

Public API specs for the [FAPI](https://fapi.iisis.ru) auto-parts platform — OEM cross-references, vehicle applicability, and parts lookup.

## Getting a key

Register at **[id.iisis.ru](https://id.iisis.ru)** and issue a key on the "Keys" page of your account. A new account starts on a trial package of credits, granted once. The Catalog API repo shows [the first request](https://github.com/fapi-dev/catalog-openapi#getting-a-key).

VIN decoding is billed to a prepaid balance of its own, not to the trial package.

The Catalog API also works from an AI assistant as an MCP server, with the same key and the same billing per method: [setup](https://github.com/fapi-dev/catalog-openapi#use-it-from-an-ai-assistant-mcp).

## What's published

| Repo | What it is |
|---|---|
| [`catalog-openapi`](https://github.com/fapi-dev/catalog-openapi) | OpenAPI 3.0 spec for the Catalog API. [Live docs](https://fapi-dev.github.io/catalog-openapi/). |
| [`auto-parts-cross-reference`](https://github.com/fapi-dev/auto-parts-cross-reference) | A sample of the auto parts cross-reference database (OE and aftermarket part numbers linked), with the schema and the load commands for MySQL, MariaDB and PostgreSQL. |
| [`auto-part-numbers`](https://github.com/fapi-dev/auto-part-numbers) | A sample of the auto parts part numbers database (OE and aftermarket part numbers with names, by brand), the list of brands with their counts, and the schema and the load commands for MySQL, MariaDB and PostgreSQL. |

## Products this org integrates with

- **Catalog by Make** — make / model / modification → parts catalog with OEM cross-references.
- **Vindec** — VIN → catalog ID, drop-in for catalog-driven applications.

## Questions

`development.iisis@gmail.com` or **[fapi.iisis.ru](https://fapi.iisis.ru)**.

---

<sub>Maintained by the team behind <a href="https://iisis.ru">iisis.ru</a>.</sub>
