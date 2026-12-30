# kogroofs.com: site rules

This file is public. Never put private business notes, history, plans or customer details in this repository.

Run `python3 .claude/site_check.py` before every publish. It has to say `0 problem(s)`. If it fails, fix the page, not the check.

1. **Dates only move for real changes.** `dateModified`, the visible "Updated" line and the sitemap `lastmod` change only when a page's main content changes in a meaningful way, and they have to agree. Menu, footer, form fine print and other template edits don't count. `hail_pages.py` and `town_hail.py` manage their own dates.
2. **Never change or delete a page's address** without the owner's OK. If a page goes, fix its links and remove it from `sitemap.xml` and `llms.txt` in the same change.
3. **Schema matches the page.** FAQ answers in JSON-LD say exactly what the visible answer says. No review or rating schema on the business itself.
4. **Every indexable page** has a unique title, a unique description, one H1, the right canonical, and a listing in `sitemap.xml` and `llms.txt`. Noindex pages stay out of both.
5. **No look-alike pages.** Every town page needs its own real local facts. One strong page per real question.
6. **No hidden text.**
7. **Only true claims, with sources.** Confirm any credential or company claim with the owner before it goes on a page.
8. **Business info matches the Google profile exactly.** No street address on the site.
9. **One big change at a time.**
10. **Forms.** Every form that takes contact details links to `privacy.html`. Every form that takes a phone number says how to stop texts. If a form, tool or outside service changes what it collects or where it goes, update `privacy.html` in the same change.
11. **Outside links.** Before a link to another site goes on a page, open it in a real browser. A saved copy doesn't count, because cities move their sites. Use Texas or national sources, never another roofer's site or another state's local office. Then add it to `.claude/outside_links.json` with the date. Reopen the whole list every three months, city permit pages first, because permit rules change too.

Write "KOG" or "we," not the owner's name, except on the About page.
