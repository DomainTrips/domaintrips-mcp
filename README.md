# DomainTrips MCP Server

**Live domain, DNS, SSL, email, security and SEO checks for AI assistants. Graded, explained and ready to act on.**

DomainTrips gives your AI assistant real answers about any domain, website, IP address or email setup. Ask when a domain expires, why mail lands in spam, or what a site is missing in its security headers. The answer comes back with a score, a letter grade and the exact fix.

It is a hosted (remote) MCP server. There is nothing to install, build or run. Add one URL to your AI client, add your API key, and start asking.

| | |
|---|---|
| **Server URL** | `https://api.domaintrips.com/v1/mcp` |
| **Transport** | Streamable HTTP |
| **Registry name** | `com.domaintrips/domaintrips` (official MCP Registry) |
| **Website** | https://domaintrips.com/mcp |
| **API keys** | https://domaintrips.com/api-keys |
| **Docs** | https://domaintrips.com/docs |
| **Pay per call, no account** | [DomainTrips on Glama](https://glama.ai/mcp/connectors/com.domaintrips/domaintrips) |
| **Support** | support@domaintrips.com |

---

## Contents

- [Why DomainTrips](#why-domaintrips)
- [Quick start](#quick-start)
- [Connect your client](#connect-your-client)
- [What you can ask](#what-you-can-ask)
- [Example session](#example-session)
- [Monitoring](#monitoring)
- [Authentication](#authentication)
- [Pricing](#pricing)
- [Limits and fair use](#limits-and-fair-use)
- [Safety and privacy](#safety-and-privacy)
- [FAQ](#faq)

---

## Why DomainTrips

- **Answers, not raw data.** Graded checks return a score, a letter grade and findings with plain fixes. SSL is graded A+ to F, security headers name the exact header to add, and email checks list fixes in priority order.
- **Two views of DNS.** DNS answers come from a public resolver and from the domain's own authoritative nameservers, so you can see at once whether they agree.
- **WHOIS in plain words.** Every status code is explained, and personal contact data is always removed.
- **One connection for a full audit.** Domain, DNS, email, SSL, security, SEO and network checks sit behind one URL and one key, so your assistant can review a whole site in one conversation.
- **Clean, consistent JSON.** Every tool returns the same structure, so agents and scripts can read results without guesswork.
- **You only pay for answers.** Failed calls are never charged.

---

## Quick start

1. Create a free account and an API key at https://domaintrips.com/api-keys.
2. Add the server to your client using one of the examples below.
3. Ask a question, for example:

   > *When does github.com expire, and is its SSL certificate healthy?*

Listing the tools needs no key, so you can see everything on offer before you sign up.

---

## Connect your client

Replace `YOUR_API_KEY` with your key.

<details open>
<summary><strong>Claude Code</strong></summary>

```bash
claude mcp add --transport http domaintrips https://api.domaintrips.com/v1/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

</details>

<details>
<summary><strong>Cursor</strong></summary>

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

</details>

<details>
<summary><strong>VS Code</strong></summary>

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

</details>

<details>
<summary><strong>Windsurf</strong></summary>

Open Settings, Cascade, MCP servers, View raw config, and add:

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

</details>

<details>
<summary><strong>Claude Desktop</strong></summary>

Claude Desktop connects through the free `mcp-remote` bridge, which needs Node.js. Open Settings, Developer, Edit Config, and add:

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

</details>

<details>
<summary><strong>n8n</strong></summary>

Add an AI Agent, then an **MCP Client Tool** node:

- **Endpoint:** `https://api.domaintrips.com/v1/mcp`
- **Transport:** HTTP Streamable
- **Authentication:** Header Auth, name `Authorization`, value `Bearer YOUR_API_KEY`

</details>

<details>
<summary><strong>Glama (no DomainTrips account)</strong></summary>

Open [DomainTrips on Glama](https://glama.ai/mcp/connectors/com.domaintrips/domaintrips) and connect through Glama Router. You pay Glama per successful call, and each tool comes with free calls to try it first. No DomainTrips key is needed.

</details>

<details>
<summary><strong>Any other MCP client</strong></summary>

Use the server URL with Streamable HTTP and send your key as `Authorization: Bearer YOUR_API_KEY` or `X-Api-Key: YOUR_API_KEY`.

If a client cannot send headers, add the key to the URL as `?api_key=YOUR_API_KEY`. A key in a URL can end up in logs, so use a header whenever your client allows it.

</details>

---

## What you can ask

The server covers the checks you would otherwise run across many browser tabs. New tools are added over time, and your client always sees the current list.

| Area | Example tools | Example question |
|---|---|---|
| **Domains and WHOIS** | `whois-lookup`, `domain-age-checker`, `domain-expiry-checker`, `registrar-checker`, `domain-history`, `domain-valuation`, `domain-parking-checker`, `bulk-domain-checker` | Who is the registrar of github.com, and when does it expire? |
| **DNS** | `dns-lookup`, `dns-propagation`, `dnssec-checker`, `dns-ttl-checker`, `ns-record-checker`, `dns-health-checker`, `subdomain-finder` | Has my DNS change reached the world yet? |
| **Email** | `spf-dkim-dmarc-checker`, `deliverability-checker`, `mx-record-checker`, `mx-health-checker`, `bimi-checker`, `tls-grade`, `txt-record-checker` | Why does our mail land in spam? |
| **SSL and TLS** | `ssl-checker`, `ssl-certificate-decoder`, `hsts-checker`, `http2-checker` | Is this certificate healthy, and when does it expire? |
| **Web security** | `security-headers`, `csp-checker`, `cors-checker`, `waf-detector`, `blacklist-checker`, `phishing-detector`, `malware-checker`, `safe-browsing-checker`, `domain-reputation`, `website-trust-score` | What is this site missing in its security headers? |
| **SEO and pages** | `meta-tag-checker`, `open-graph-checker`, `schema-markup-checker`, `robots-txt-checker`, `sitemap-checker`, `canonical-tag-checker`, `google-index-checker`, `redirect-checker`, `page-size-analyzer`, `mobile-friendly-test`, `website-screenshot`, `tech-stack-detector` | Can Google index this page, and what is it built with? |
| **IP and network** | `ip-lookup`, `asn-lookup`, `reverse-ip-lookup`, `hosting-checker`, `cdn-checker`, `server-location`, `ping-tool`, `traceroute-tool`, `ipv6-checker` | Who hosts this site, and where is the server? |
| **Domain finders** | `domain-search`, `domain-name-ideas`, `brandable-domain`, `premium-domain-finder`, `domain-typo-generator`, `deleted-domain-finder`, `expiring-domain-finder`, `punycode-converter` | Find short brandable names for a coffee subscription. |

---

## Example session

> **You:** Check cloudflare.com for me. Is its mail set up well, and how strong is its SSL?
>
> **Assistant:** runs `deliverability-checker` and `ssl-checker`, then replies with the grade for each, the findings that cost points and the exact records or settings to change.

---

## Monitoring

The same DomainTrips account also gives you **domain and website monitoring** through the DomainTrips API:

- **Domain monitoring:** domain and SSL certificate expiry with reminders, plus registrar and nameserver details from every check.
- **Website monitoring:** uptime, response times and status codes, with stored screenshots.
- **Alerts and webhooks** when something goes down or is about to expire, with maintenance windows to keep planned work quiet.
- **Check history** for every monitor.

Monitoring is part of the DomainTrips API and dashboard, not a set of MCP tools. Set it up at https://domaintrips.com/docs.

---

## Authentication

- Listing the tools works without a key.
- Calling a tool needs an API key from your DomainTrips account. It is the same key that works on the REST API.
- You can switch a key off in your dashboard at any time, and every connected assistant stops at once.

---

## Pricing

- Tool calls use your DomainTrips credits, exactly like the REST API.
- Only successful calls are charged.
- A free plan is included. Paid plans add more credits: https://domaintrips.com/pricing
- On Glama, you pay per call through Glama instead, with no DomainTrips account needed.

---

## Limits and fair use

Your plan's per-minute and per-hour limits apply to MCP calls too, so a runaway agent cannot drain your balance in seconds.

---

## Safety and privacy

- Almost every tool only reads public information. None of them change your domains, DNS or websites.
- The one exception is `heartbeat`, which creates and manages heartbeat monitors in your own account.
- Personal contact data is removed from WHOIS records.
- Every call appears in your dashboard like any other API call.

---

## FAQ

**What is an MCP server?**
MCP (Model Context Protocol) is an open standard that lets AI assistants use outside tools. A server publishes a list of tools, and the assistant picks the right one when you ask a question.

**Which AI apps can use it?**
Any client that supports remote MCP servers over Streamable HTTP, including Claude Code, Cursor, VS Code, Windsurf and n8n. Claude Desktop connects through the free `mcp-remote` bridge.

**Do I need an account?**
To call tools with your own key, yes. A free plan is included. You can also pay per call on Glama without a DomainTrips account. Listing the tools needs no account at all.

**Is the data live?**
Yes. Checks run against the live internet. Repeat lookups may be served from a short cache, and cached answers are billed like fresh ones.

**Is it the same data as the website and the REST API?**
Yes. The MCP server runs the same tool engine as domaintrips.com and the REST API, with the same limits and logs.

**How is this different from a plain WHOIS or DNS tool?**
Most tools return raw records. DomainTrips grades the result, explains it in plain words and lists what to fix, so your assistant gives you an answer instead of a data dump.

---

## Also from DomainTrips

- **Free web tools:** https://domaintrips.com/tools
- **REST API and docs:** https://domaintrips.com/docs
- **Browser extension and WordPress plugin:** https://domaintrips.com/apps

---

## License

MIT. This repository describes the hosted DomainTrips MCP server. The service itself is provided by DomainTrips under its [terms of service](https://domaintrips.com/terms-of-service).
