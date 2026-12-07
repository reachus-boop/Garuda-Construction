# Week 1 search and AI readiness status

Checked: 7 December 2026. This is a progress record, not a claim that the full release or tracking setup is complete.

## Completed checks

- The user confirmed that the current package prices, office hours, service areas and project details shown on the site are accurate. This confirmation does not independently verify all other claims or grant permission to use additional client material.
- Google URL Inspection reports the live homepage and `/interior-design` are indexed, crawling and indexing allowed, successful fetch, and Google-selected canonical is the inspected URL. The most recent crawls displayed were 5 December and 20 November respectively. The homepage inspection displayed a temporary sitemap processing error; the earlier property-level sitemap report showed success on 6 December, so recheck rather than assume a sitewide error.
- Live `/robots.txt` permits general public crawling and advertises the sitemap. This is not a CDN or firewall crawler-access test.
- Bing lists the Garuda property. Its imported sitemap showed success, 48 discovered URLs, zero errors and zero warnings on 7 December. Bing reported that property data could take up to 48 hours to process.
- Latest recorded Google web search baseline: 8 November–5 December, 57 clicks, approximately 3,190 impressions, CTR 1.8% and average position 11.5. Bing's keyword/citation baselines remain preliminary until processing completes.
- The local 51-URL sitemap parses with no duplicate entries; the HTML JSON-LD blocks parse successfully. Local area-page integrity checks passed. Three prepared interior pages and the homepage responded successfully on localhost in the previous check.

## Outstanding before week 1 can be marked complete

1. Gain access to Garuda's production hosting project and existing Google Tag Manager container. The currently visible Vercel workspace does not expose Garuda. The local checkout has many modified/untracked paths and is not linked to a Vercel project; review these changes before deployment.
2. Audit the existing production Analytics measurement ID `G-D64NQCNLNW` and GTM container before changing configuration. Garuda's new GA4 stream is `G-TBG78FQV99`, but it is not confirmed to be collecting production data. Determine whether the old stream is still needed and avoid duplicate collection.
3. Deploy and test the reviewed changes. The money-guarantee removal, FAQ correction, homepage/navigation changes and new interior pages are local only.
4. Verify live page views and phone, WhatsApp and successful enquiry events in GA4 Realtime/DebugView without submitting a false production lead or transmitting enquiry text. Mark `generate_lead` as a key event once verified.
5. Inspect the production residential, Chennai-cost and approvals pages and the new interior pages after they are deployed. Confirm crawler and CDN behavior for the relevant bots; a successful browser request or robots.txt alone is not proof that bots can fetch the pages.
6. Once Bing's reports have processed, record the latest comparable query/page baselines and AI Performance data. Review Google and Bing sitemaps again following release. Indexing and rankings are never guaranteed.
