# b2bsearch

B2B prospect lists through an API. Send filters (job title, seniority, country, industry, company size) or a list of company domains, and get back people, companies, decision makers and work emails as rows.

Everything runs as Apify Actors: [apify.com/b2bsearch](https://apify.com/b2bsearch). Call them over the Apify API, from n8n, or as tools inside an agent. Counting how many people match a filter is free, so you can size a list before paying for it.

## Repositories

| Repo | What it is |
|---|---|
| [mcp](https://github.com/keyvwin/mcp) | MCP server: new hires, decision makers, lookalike companies, company email format, people search |
| [b2bsearch-plugin](https://github.com/keyvwin/b2bsearch-plugin) | Plugin hub for Claude Code, Cursor and Grok Bot, with links to the focused plugins below |
| [b2b-leads-finder](https://github.com/keyvwin/b2b-leads-finder) | Lead lists with emails by title, country, industry and company size |
| [full-icp-search](https://github.com/keyvwin/full-icp-search) | Size an ideal customer profile, then pull the people and companies in it |
| [contact-finder](https://github.com/keyvwin/contact-finder) | Emails and phone numbers for people you already have |
| [phone-number-finder](https://github.com/keyvwin/phone-number-finder) | Mobile numbers by profile URL, email, or name and domain |
| [hiring-signals](https://github.com/keyvwin/hiring-signals) | Who is hiring, for what role, and whom to contact there |
| [account-signals](https://github.com/keyvwin/account-signals) | New hires, lookalike companies and email format per account |
| [skills](https://github.com/keyvwin/skills) | Agent skills for lead lists, contact enrichment and account signals |
| [workflows](https://github.com/keyvwin/workflows) | Step-by-step guides and n8n templates |

## Quick start

MCP server in Claude Code:

```bash
claude mcp add --scope user b2bsearch -e APIFY_TOKEN=<your token> -- npx -y @b2bsearch/mcp
```

Plugin for Claude Code:

```bash
claude plugin marketplace add keyvwin/b2bsearch-plugin
```

You need an [Apify account](https://apify.com) and a token from Console → Settings → Integrations. Pricing is per result, and the Pricing tab of each Actor has the numbers.

## Guides

Step-by-step guides with prompts and inputs to copy: [B2B lead generation guide](https://blog.sputnik.io/b2b-lead-generation-guide). It links every guide by task: lead lists, work emails, CRM enrichment for HubSpot, Salesforce and Attio, n8n workflows, and Claude Code sessions
