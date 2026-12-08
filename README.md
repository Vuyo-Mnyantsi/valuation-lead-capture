# Consent-based home valuation lead capture

A lead-capture pilot for South African estate agents. A homeowner opts in on a landing page, the lead is saved to a CRM with a record of their consent, the agent is alerted, and the owner gets a confirmation email. The agent then follows up with a valuation (CMA).

Built with Claude (Anthropic), n8n and Notion. An earlier version was built in Make. **Status: pilot in progress, not production-ready.**

## Why opt-in

The first idea was to look up owners by street and message them all. In South Africa, unsolicited electronic marketing to people who have not opted in is restricted under POPIA and the ECTA, and WhatsApp requires opt-in for business messages. So this system starts from the owner asking for a valuation and agreeing to be contacted.

## How it works

1. **Landing page** (`index.html`): the owner enters their details, answers "Would you like a free valuation?" (Yes/No), says whether they are thinking of selling, ticks the channels they allow, and gives consent. The page sends the consent wording and a timestamp with every submission.
2. **Webhook**: the form posts to an n8n webhook.
3. **n8n workflow** (`n8n/valuation-lead-workflow.json`):
   - Drops entries without consent or that trip the hidden spam field
   - Creates a lead row in Notion, including the consent record
   - Emails the agent an alert
   - If the owner said Yes and allowed email, emails them a confirmation with an opt-out line
4. **Agent follow-up**: the agent adds real comparable sales to the lead and sends the valuation report.

```
Landing page -> Webhook -> Consent/spam check -> Notion row -> Agent alert -> Owner confirmation
```

## Status

| Part | Status |
|---|---|
| Landing page with consent capture | Built |
| Privacy notice page | Draft, not legally reviewed |
| n8n workflow | Built and imported; end-to-end testing still in progress |
| Make version (earlier) | Tested once with a dummy lead: the Notion row and agent alert worked. One request fired the scenario four times, so duplicate protection is still needed |
| Owner confirmation email | Failed in Make (Gmail connection type mismatch). Rebuilt in n8n using SMTP; not yet confirmed working |
| Automatic deletion of leads after 6 months | Not built. Deletion currently has to be done by hand |
| CMA generation | Manual. Comparable sales must come from a licensed data source; the system does not invent comps |
| WhatsApp and SMS | Not built. WhatsApp needs a Business API provider and Meta-approved templates |

## Setup

1. **Notion:** create a database with these properties: Lead (title), First name, Surname, Address, Cell (phone), Email, Valuation requested (select), Selling intent (select), Consent given (checkbox), Consent text, Consent time, Status (select), Source.
2. **n8n:** import `n8n/valuation-lead-workflow.json`. Add a Notion credential and pick your database in the "Save lead to Notion" node. Add an SMTP credential (for Gmail: `smtp.gmail.com`, port 465, SSL, and a Google app password) to both email nodes.
3. **Placeholders:** replace `[Agent name]`, `[Agency name]` and the email addresses in the workflow. In `index.html` and `privacy-notice.html`, replace the bracketed placeholders.
4. **Publish the workflow** and copy the Production webhook URL into `WEBHOOK_URL` in `index.html`.
5. **Host** `index.html` and `privacy-notice.html` in the same folder on a public HTTPS site.

The n8n instance must be reachable from the internet over HTTPS, or the form cannot submit.

## Security and compliance notes

- Never commit a real webhook URL, credentials or lead data to a public repository. Anyone with the URL can send junk to it.
- The privacy notice is a draft and **has not been reviewed by an attorney**. Get legal review, including on cross-border data transfers and the Information Officer registration, before using it.
- Deleting old leads is a commitment made in the notice. Make sure you can actually honour it before publishing.
- This is not legal advice.

## Known limitations

- No duplicate protection: a retried request could create duplicate rows and alerts.
- The form posts without reading the response, so a failed submission is not always shown to the owner as an error.
- Everything depends on the n8n server staying online. A silent outage means lost leads, so add an uptime monitor.

## Roadmap

- Duplicate protection
- Automatic 6-month deletion routine
- Double opt-in confirmation link
- WhatsApp channel through an approved provider
- CMA report template fed by licensed comps data

## Licence

See the `LICENSE` file if the repository has one. Otherwise no licence is granted yet; add one before others reuse this.
