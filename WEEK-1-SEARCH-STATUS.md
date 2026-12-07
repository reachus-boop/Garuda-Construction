# Week 1 search and AI readiness status

Checked: 7 December 2026. This is a progress record; week 1 is not complete until the remaining tracking access and measurement checks are resolved.

## Completed checks

- The user confirmed that the package prices, office hours, service areas and project details shown on the site are accurate. This does not independently verify other claims or grant permission to use additional client material.
- The production Vercel project is `garuda-construction`, connected to `reachus-boop/Garuda-Construction` on `main`. Commit `fd8f14f` is ready in production. It includes the updated homepage, navigation, shared hero threads, new interior pages, FAQ and money-guarantee copy changes, and SEO documentation.
- The production homepage serves Deepa’s Residence as its hero image; the logo renders at 37px and the consultation button at 40px on desktop. The production homepage and a service hero load the new cache-busted CSS and thread canvas.
- Google Search Console accepted a sitemap resubmission on 7 December. The earlier property report showed `/sitemap.xml` successful with 48 discovered URLs and last read 6 December; Google has not yet refreshed its processed count after this submission.
- Bing Webmaster Tools shows `/sitemap.xml` submitted and crawled on 7 December, status Success, 48 URLs discovered, zero errors and zero warnings. Its AI Performance report showed zero citations and zero cited pages for 7 September–6 December.
- Google URL Inspection reported the new budget page as “Discovered — currently not indexed,” the kitchen page as “Discovered — currently not indexed,” and the wardrobe page as “URL is unknown to Google.” Google accepted indexing requests for all three.
- Bing URL Inspection reported the three new interior pages as not discovered. Bing accepted indexing requests for each page. The new pages have self-referencing canonicals, no `noindex` directive, and concise titles.
- Bing reports the residential and Chennai-cost pages as indexed. Their current live URL tests both say they can be indexed and show no SEO/GEO issues; warnings on their older indexed crawl appear stale.
- Bing’s approvals-page index record said indexing was disallowed, but its live URL test says the page can be indexed and identified an overly long title. Bing accepted an indexing request. The title has been shortened in the pending follow-up release.
- Google URL Inspection accepted sitemap and indexing actions for the new pages. Two attempts to inspect `/residential-construction` returned the temporary message “Something went wrong; try again in a few hours.” The remaining Google checks for residential, Chennai cost and approvals need another attempt later.
- Google’s latest recorded web baseline remains 8 November–5 December: 57 clicks, about 3,190 impressions, 1.8% CTR and average position 11.5. Bing’s comparable search baseline still needs a later check after processing.
- The new GA4 property is `properties/567769601` with stream `G-TBG78FQV99`. Its Home report says “No data received from your website yet.” The live `/api/analytics-config` endpoint still returns `G-D64NQCNLNW`.
- The production pages reference GTM container `GTM-5CPF6SHX`. The signed-in Google Tag Manager account does not list that container, so its tags and the old measurement stream cannot be audited. No tracking configuration was changed.

## Outstanding before week 1 can be marked complete

1. Deploy the pending approvals-title correction and refreshed sitemap date, then resubmit the sitemap and request a fresh Bing inspection for the approvals URL.
2. Grant the signed-in account `jayant.narkhede52@gmail.com` view access to GTM container `GTM-5CPF6SHX` so its existing GA4 tags can be audited. Decide whether the old stream must continue before switching or adding tags.
3. After the tracking configuration is agreed, verify page views, phone and WhatsApp interactions, and successful enquiry events in GA4 Realtime/DebugView without creating a false production lead or transmitting enquiry text. Mark `generate_lead` as a key event only after it is verified.
4. Retry the remaining Google URL inspections after the temporary Search Console inspection error clears. Check indexing again for all three interior pages after Google processes the accepted crawl requests.
5. Recheck the sitemap’s processed URL count and Bing’s query/page baselines after the crawlers have had time to process the release. Check the Bing interior pages and approvals page again after their indexing requests.
6. Recheck current public crawler access for Googlebot, Bingbot and AI search crawlers. The SEO MCP fetch failed with a public-host resolution error, so its robots/sitemap validation did not complete. A regular browser response alone does not prove CDN or firewall access for each crawler.

Search indexing, rankings and AI citations are not guaranteed by a request or a sitemap submission.
