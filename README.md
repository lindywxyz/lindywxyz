# Lindy Wong

I build internal tools for fundraising and marketing teams. The projects below run (or ran) in production at LongHash Ventures, a venture fund in Singapore. Each repo is a clean portfolio copy with no client or fund data.

## Projects

**[LP CRM and fundraising platform](https://github.com/lindywxyz/longhash-lp-crm)**
The fund's CRM for limited partners, built to replace HubSpot during the Fund III raise. Daily AI-assisted LP discovery, Claude-drafted outreach sent to Gmail for human review, Gmail/Calendly/HubSpot/Fireflies sync, weekly Slack reports, and an MCP connector so each teammate's Claude can read and update the CRM.
`Next.js` `TypeScript` `Postgres (Neon)` `Claude API` `MCP` `Vercel Cron`

**[Email campaign mailer](https://github.com/lindywxyz/longhash-mailer-system)**
An in-house newsletter tool that replaced a paid email platform. Tag-based audiences, template editor, rate-limited sending, open and click tracking, and signed unsubscribe links.
`Next.js` `SQLite` `Resend` `Docker`

**[Gated webinar page](https://github.com/lindywxyz/longhash-webinar-gate)**
A single-file landing page that trades a webinar replay for an email. Leads go to HubSpot, conversions to GA4, and the video unlocks in place.
`HTML` `JavaScript` `HubSpot Forms API` `GA4`
