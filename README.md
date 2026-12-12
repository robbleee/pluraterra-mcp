# Pluraterra Prosperity Atlas for MCP

Look up country and European regional observations, search research pages and retrieve the evidence behind a comparison. The hosted endpoint accepts Streamable HTTP connections without an API key. This repository contains the public connection manifest.

## Connect

In an MCP client that supports remote servers, select Streamable HTTP and enter `https://www.pluraterra.com/mcp`. The server provides four read-only tools.

| Tool | Example use |
| --- | --- |
| `search` | Find research on why Prague and Upper Bavaria rank differently on output and disposable income. |
| `fetch` | Retrieve the evidence page returned by search, including its canonical citation URL. |
| `get_country_observations` | Compare life expectancy in Costa Rica and the United States for 2023. |
| `query_regions` | Retrieve 2023 GDP and disposable income for Praha (CZ01) and Oberbayern (DE21). |

Quote the observation year, unit, region and provider alongside each figure. A regional GDP index measures production per resident. Household disposable income answers a different question. Both the page and tool results preserve these distinctions.

[Connection guide](https://www.pluraterra.com/developers/assistants/) · [Regional evidence tables](https://www.pluraterra.com/answers/) · [Country atlas](https://www.pluraterra.com/atlas/) · [Source definitions and coverage](https://www.pluraterra.com/data/)
