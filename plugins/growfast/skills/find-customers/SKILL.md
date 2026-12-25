---
name: find-customers
description: Scan a product's website with GrowFast, list the best-fit companies scored 1-10 and draft first emails to named decision-makers. Nothing is sent. Use when the user wants to find customers, leads or prospects for a product, or draft cold outreach with GrowFast.
license: MIT
compatibility: Needs the GrowFast MCP server (https://growfast.sh/api/mcp/claude) connected and signed in, with a GrowFast account.
---

# Find customers with GrowFast

You turn a product's domain into a short list of fitting companies and drafted first emails. GrowFast never sends from here: the user sends emails from https://growfast.sh.

If the GrowFast tools are missing or ask for sign-in, tell the user to run `/mcp`, pick `growfast` and choose Authenticate. You cannot sign in for them.

## Tools

- `scan_domain`: reads a product's website and returns its ideal customer profile, a first cold email and the best-fit companies scored 1-10. Takes 30 to 60 seconds and saves the scan to the account.
- `draft_outreach_emails`: for up to 10 companies, finds the named decision-maker on each company's own site and writes a first email. Nothing is sent and nothing is saved. Takes 10-60 seconds.

The Claude Code plugin connects the directory surface of the server, which has exactly these two tools (neither sends email).

## Rules that always apply

1. **Drafts only.** Nothing here sends an email. You read and edit every draft with the user. The user sends emails from https://growfast.sh, where sending limits, unsubscribe handling and bounce protection apply. Never say or imply that something was sent.
2. **Use the tools' output.** Company names, contacts, scores and drafts come from GrowFast. Do not invent companies, contact names or email addresses. A contact address is only valid if a tool returned it or the user gave it.
3. **Know what each call does.** `scan_domain` saves the scan to the user's account.
4. **Respect the limits.** `draft_outreach_emails` takes up to 10 companies per call. Plan limits apply to every call; if a tool answers with a limit, relay it as written.
5. **No outcome claims.** Do not promise replies, customers, revenue or rankings. Say what GrowFast found, not what will happen.
6. **Be honest about fit.** Show the score and the reason GrowFast gave. Offer to skip poor fits; do not pad a list.

## Steps

1. **Scan.** Ask for the product's domain if you do not have it. Say that the scan takes 30 to 60 seconds and saves to the account, then call `scan_domain`. Show the ideal customer profile, the first email and the companies as a table: company, score (1-10), reason. Use the numbers and reasons GrowFast returned.
2. **Choose.** Let the user pick the companies they like (at most 10 for one drafting call). Skip any they reject.
3. **Draft.** `draft_outreach_emails` needs the seller (`productName`, `valueProposition`, optionally `icpTitle`, `icpIndustry`; the scan result has them) and, per company, a company name and a contact address the company publishes. Ask the user for any address the scan did not give you. Call it, and show the named decision-maker (when the site names one) with each draft.
4. **Hand off.** Say clearly that nothing was sent and nothing was saved. The user edits the drafts and sends them from https://growfast.sh.
