# Clawifi for Grok Build

<img src="assets/logo.png" alt="Clawifi" width="72" align="right">

Web access for your agent. [Clawifi](https://clawifi.dev/?utm_source=github&utm_medium=readme&utm_campaign=clawifi-grok-plugin) searches the web, reads pages and PDFs as Markdown, and answers a question about a page with only the passages that matter, each with its source.

## What's in the plugin

- **MCP server:** the hosted Clawifi server at `https://api.clawifi.dev/mcp?login`. It asks you to sign in with OAuth in your browser when it connects, so no API key goes into any config file.
- **Skill:** `clawifi-web` tells the agent which tool fits which request, and to check the price before a large call.

## Get started

1. Install **Clawifi** from the marketplace.
2. Under Customize, find the `clawifi` MCP server and sign in. You can create a free account on the page that opens: 1,000 credits a month, no card.
3. Ask something like "Use Clawifi to find the latest MCP specification release and cite the sources."

## Tools

All five tools are read-only.

| Tool | What it does | Credits |
| --- | --- | --- |
| `search` | Find pages on the web, scholarly papers or software packages. `read_pages` also reads the top results. | 1, plus 1 for each page read |
| `read` | Read up to 10 pages, PDFs, repositories or papers. Pass a question to get only the passages that answer it, or `find` to count an exact text. | 1 a page, 3 in a browser, 2 for each started 50 PDF pages |
| `map` | List the addresses a site has. | 1 for each started 10 addresses |
| `crawl` | Follow a site's links and return an excerpt of each page. | 1 a page, 3 in a browser |
| `extract` | Get named values from one page. | 1, or 3 in a browser |

Each answer says which endpoint it used and what it cost. `dry_run=true` shows the price without running the call.

## For reviewers

The free plan covers a full review: create an account on the sign-in page, no card. Three requests that use different tools:

1. "Use Clawifi to search the web for the Next.js 16 release notes and list the top results with their links."
2. "Use Clawifi to read https://nextjs.org/blog/next-16 and quote the minimum Node.js version it requires."
3. "Use Clawifi to extract the title, authors and publish date of the article at https://nextjs.org/blog/next-16."

## Data and privacy

- **What it runs:** nothing on your machine. The plugin declares one remote MCP server. It has no hooks, scripts or local code.
- **What it sends:** the arguments of the tool your agent calls (queries, questions, addresses, crawl and extraction settings) to `https://api.clawifi.dev/mcp`. No other files or data.
- **What is stored:** request history and credit usage for your account, which you can see at https://clawifi.dev/console.
- Privacy policy: https://clawifi.dev/privacy
- Terms: https://clawifi.dev/terms

## Support

Docs: https://clawifi.dev/docs/remote-mcp
Email: support@clawifi.dev
Issues: https://github.com/ReARCLabs/clawifi-mcp/issues
Security: see [SECURITY.md](SECURITY.md)

## Local testing

Copy this repository to `~/.cursor/plugins/local/clawifi` and restart the editor.

## License

MIT © ReARC Labs Inc.
