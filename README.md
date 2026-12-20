# DomainTrips MCP Server: Domain, DNS, SSL, Email & SEO Checks for AI Assistants

DomainTrips MCP gives your AI assistant live domain and website checks that come back graded and explained, not as raw data. Ask whether a domain is about to expire, why mail lands in spam, or what a site is missing in its security headers, and the answer comes with a score and the fix.

It is a hosted (remote) MCP server. There is nothing to install or build. Add the URL to Claude, Cursor, VS Code, Windsurf, n8n or any client that supports Streamable HTTP, add your API key, and ask.

- **Server URL:** `https://api.domaintrips.com/v1/mcp` (Streamable HTTP)
- **Website:** https://domaintrips.com/mcp
- **Docs:** https://domaintrips.com/docs
- **API keys and sign-up:** https://domaintrips.com/register
- **Registry name:** `com.domaintrips/domaintrips` (official MCP Registry)
- **Support:** support@domaintrips.com

## Why use DomainTrips MCP

- **Answers, not raw data.** Checks return a grade or score and say what to fix. SSL is graded A+ to F, security headers name the exact header to add, and email checks list fixes in priority order.
- **Deeper DNS.** DNS answers come from a public resolver and from the domain's own authoritative nameservers, so you can see whether they agree.
- **Plain-English WHOIS.** Status codes are explained in plain words, and personal contact data is always removed.
- **One connection for a whole audit.** Domain, DNS, email, SSL, security, SEO and network checks sit behind one URL and one key, so your assistant can run a full review in a single conversation.
- **You only pay for answers.** Calls use your DomainTrips credits. Failed calls are not charged.

## Quick start

1. Create an account and an API key: https://domaintrips.com/register
2. Add the server to your client (examples below).
3. Ask a question, for example: *"When does example.com expire, and is its SSL certificate healthy?"*

Listing the tools needs no key, so you can see what is on offer before you sign up.

## Connect your client

Replace `YOUR_API_KEY` with your key.

### Claude Code

```bash
claude mcp add --transport http domaintrips https://api.domaintrips.com/v1/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "domaintrips": {
      "url": "https://api.domaintrips.com/v1/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "domaintrips": {
      "type": "http",
      "url": "https://api.domaintrips.com/v1/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Windsurf

Add this in Settings, Cascade, MCP servers, View raw config:

```json
{
  "mcpServers": {
    "domaintrips": {
      "serverUrl": "https://api.domaintrips.com/v1/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Claude Desktop

Claude Desktop connects through the free `mcp-remote` bridge, which needs Node.js. Add this under Settings, Developer, Edit Config:

```json
{
  "mcpServers": {
    "domaintrips": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.domaintrips.com/v1/mcp", "--header", "Authorization:${AUTH}"],
      "env": { "AUTH": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### n8n

Add an AI Agent, then an **MCP Client Tool** node. Set the endpoint to `https://api.domaintrips.com/v1/mcp`, the transport to **HTTP Streamable**, and the authentication to **Header Auth** with the name `Authorization` and the value `Bearer YOUR_API_KEY`.

### Any other MCP client

Use the server URL with Streamable HTTP and send your key as `Authorization: Bearer YOUR_API_KEY` (or `x-api-key`). If a client cannot send headers, you can put the key in the URL as `?api_key=YOUR_API_KEY`. A key in a URL can end up in logs, so use the header whenever your client allows it.

## What you can ask

The server covers the checks you would otherwise run in a dozen browser tabs. New tools are added over time, and your client always sees the current list.

| Area | Example tools | Example question |
|---|---|---|
| Domains and WHOIS | `whois-lookup`, `domain-age-checker`, `domain-expiry-checker`, `registrar-checker`, `domain-history`, `domain-valuation`, `domain-parking-checker`, `bulk-domain-checker` | Who owns northwind.io, and when does it expire? |
| DNS | `dns-lookup`, `dns-propagation`, `dnssec-checker`, `dns-ttl-checker`, `ns-record-checker`, `dns-health-checker`, `subdomain-finder` | Has my DNS change reached the world yet? |
| Email | `spf-dkim-dmarc-checker`, `deliverability-checker`, `mx-record-checker`, `mx-health-checker`, `bimi-checker`, `tls-grade`, `txt-record-checker` | Why does our mail land in spam? |
| SSL and TLS | `ssl-checker`, `ssl-certificate-decoder`, `hsts-checker`, `http2-checker` | Is this certificate healthy, and when does it expire? |
| Web security | `security-headers`, `csp-checker`, `cors-checker`, `waf-detector`, `blacklist-checker`, `phishing-detector`, `malware-checker`, `domain-reputation`, `website-trust-score` | What is this site missing in its security headers? |
| SEO and pages | `meta-tag-checker`, `open-graph-checker`, `schema-markup-checker`, `robots-txt-checker`, `sitemap-checker`, `canonical-tag-checker`, `google-index-checker`, `redirect-checker`, `page-size-analyzer`, `mobile-friendly-test`, `website-screenshot`, `tech-stack-detector` | Can Google index this page, and what is it built with? |
| IP and network | `ip-lookup`, `asn-lookup`, `reverse-ip-lookup`, `hosting-checker`, `cdn-checker`, `server-location`, `ping-tool`, `traceroute-tool`, `port-checker`, `ipv6-checker` | Who hosts this site, and where is the server? |
| Domain finders | `domain-search`, `domain-name-ideas`, `brandable-domain`, `premium-domain-finder`, `domain-typo-generator`, `deleted-domain-finder`, `expiring-domain-finder`, `punycode-converter` | Find short brandable names for a coffee subscription. |

## Example session

> **You:** Is acme-store.com close to expiring? Check its SSL too.
>
> **Assistant:** runs `domain-expiry-checker` and `ssl-checker`, then replies: *acme-store.com expires in 23 days, on 14 March. The SSL certificate is valid for another 61 days. Renew the domain this week and you are covered.*

## Authentication

Listing the tools works without a key. Calling a tool needs an API key from your DomainTrips account. It is the same key that works on the REST API. You can switch a key off in your dashboard at any time, and every connected assistant stops at once.

## Pricing and credits

Tool calls use your DomainTrips credits, exactly like the REST API. Each tool's description states its credit cost. Calls that fail are not charged. A free plan is available, and the paid plans are on https://domaintrips.com/pricing.

## Limits and fair use

Your plan's per-minute and per-hour limits apply to MCP calls, so a runaway agent cannot drain your balance in seconds.

## Safety and privacy

- The tools look at public information. They do not change your domains, DNS or websites.
- Personal contact data is removed from WHOIS records.
- Your usage appears in your dashboard like any other API call.

## FAQ

**What is an MCP server?**
MCP (Model Context Protocol) is an open standard that lets AI assistants use outside tools. A server publishes a list of tools, and the assistant picks the right one when you ask a question.

**Which AI apps can use it?**
Any client that supports remote MCP servers over Streamable HTTP, including Claude Code, Cursor, VS Code, Windsurf and n8n. Claude Desktop connects through the free `mcp-remote` bridge.

**Do I need an account?**
Yes, to call tools. Calls use your own API key and credits. Listing the tools needs no account.

**Is the data live?**
Yes. Checks run against the live internet. Repeat lookups may be served from a short cache, and cached answers are billed like fresh ones.

**Is it the same data as the website and the REST API?**
Yes. The MCP server runs the same tool engine as domaintrips.com and the REST API, with the same limits and logs.

**How is this different from a plain WHOIS or DNS tool?**
Most tools return raw records. DomainTrips grades the result, explains it in plain words and lists what to fix, so your assistant can give you an answer instead of a data dump.

## Also from DomainTrips

- **Free web tools:** https://domaintrips.com/tools
- **REST API and docs:** https://domaintrips.com/docs
- **Apify Actors:** https://apify.com/domaintrips
- **Chrome extension and WordPress plugin:** https://domaintrips.com/apps

## License

MIT. This repository describes the hosted DomainTrips MCP server. The service itself is provided by DomainTrips under its [terms of service](https://domaintrips.com/terms-of-service).
