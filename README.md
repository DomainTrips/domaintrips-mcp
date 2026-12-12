# DomainTrips MCP

Remote MCP server that gives AI assistants live facts about any domain, URL or IP: WHOIS and domain age, DNS, SSL, IP and hosting, redirects, SEO tags, security headers and tech stack. 69 tools.

- **Server URL:** `https://domaintrips.com/mcp/v1` (Streamable HTTP)
- **Website:** https://domaintrips.com/mcp
- **Docs:** https://domaintrips.com/docs
- **Registry name:** `com.domaintrips/domaintrips`

## Get a key

Make an API key at https://domaintrips.com/dashboard/api-keys. Listing the tools needs no key. Calls cost credits, and failed calls are free.

## Connect

**Claude Code**

    claude mcp add --transport http domaintrips https://domaintrips.com/mcp/v1 --header "X-API-Key: sk_YOUR_KEY"

**Cursor** (`mcp.json`)

    {
      "mcpServers": {
        "domaintrips": {
          "url": "https://domaintrips.com/mcp/v1",
          "headers": { "X-API-Key": "sk_YOUR_KEY" }
        }
      }
    }

**Claude or ChatGPT custom connector**

    https://domaintrips.com/mcp/v1?api_key=sk_YOUR_KEY

## Example questions

- When does example.com expire, and who is the registrar?
- What is this site built with?
- Are the security headers on my site OK?
