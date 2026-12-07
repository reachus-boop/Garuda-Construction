# Garuda Construction: search and AI visibility plan

Updated: 7 December 2026. This plan covers Google Search, Bing and AI discovery, with qualified enquiries as the outcome. Rankings, indexing, AI citations and recommendations cannot be guaranteed.

## Current baseline

- Google Search Console, web search, 8 November–5 December 2026: 57 clicks, approximately 3,190 impressions, 1.8% CTR and average position 11.5. Average position is an impression-weighted aggregate, not a fixed ranking for every query or location.
- The homepage had 26 clicks / 850 impressions; the Chennai cost guide 2 / 651; and the CMDA/DTCP guide 5 / 577 in that period. Search Console does not show all queries and does not measure total search demand.
- Google reported the sitemap successful on 6 December, with 48 discovered pages. Its indexing report dated 4 December listed 47 indexed and 24 not indexed. Most exclusions were redirects or alternate canonicals; the later individual inspection of the Tamil Avadi page said it was indexed, illustrating report lag.
- Bing Webmaster Tools: Garuda's URL-prefix property is present. On 7 December its imported sitemap showed Success, 48 discovered URLs and no errors or warnings. The dashboard says property reports may take up to 48 hours to process. AI Performance displayed zero citations in its sampled 7 September–6 December view; recheck after processing, and do not treat it as proof of zero visibility across all AI systems.
- GA4 property **Garuda Construction**, ID 567769601, and web stream **G-TBG78FQV99** exist under the Adicrest Analytics account and are linked to Garuda's Search Console property. Enhanced measurement is off. The production site currently returns a different measurement ID, so the new stream is not yet verified as receiving live data.
- Three interior pages and the prior navbar and Chennai-cost changes exist locally, not yet deployed. They are not yet eligible for live search indexing.
- Local robots.txt allows general crawling and identifies the sitemap. This alone does not establish that a CDN or bot firewall permits each crawler.

## Week 1: access, release and measurement

1. **Bing:** Garuda is now present and its imported sitemap is successful. After processing, check Search Performance, URL Inspection, Site Explorer and AI Performance. Record exact dates and any unavailable or low-volume reports.
2. **Hosting:** Obtain access to Garuda's actual production Vercel project. Review the existing measurement ID and Tag Manager setup before changing anything, so existing tracking is not accidentally broken or duplicated.
3. **Release:** Review and deploy the prepared navbar, cost-guide and interior-page changes. Check the final clean URLs, page titles, self-referencing canonicals, internal links, sitemap and mobile navigation. Resubmit the sitemap if needed; use URL Inspection on the homepage, packages, calculator, the new interior pages and a project page. Do not describe a request as guaranteed indexing.
4. **GA4:** Configure the approved Garuda stream, redeploy and test page views, phone and WhatsApp clicks and successful enquiry events in Realtime/DebugView. Mark `generate_lead` as a key event when verified. Check for duplicate page views and prevent personal details or prefilled WhatsApp text from being sent to analytics.
5. **Baseline:** Export Google and Bing web search query and landing-page reports for the latest comparable complete 28-day windows, recording clicks, impressions, CTR and average position. Segment India where useful. Compare with the preceding equal period and annotate low-volume results.

## Weeks 2–4: improve pages that can win qualified work

1. Review the Chennai cost guide and CMDA/DTCP guide against the queries for which each actually appears. Improve the answer, title and internal links where justified. Confirm current package rates, approval rules, claims and exclusions before publishing. Assign broad construction-cost intent to the main guide and specific plot-size questions to their individual guides.
2. Use the interior service page for overall interior design; the prepared modular-kitchen and wardrobe pages for those specific projects; and the interior budget guide for quote-comparison questions. Monitor query-to-page overlap; distinct intent reduces overlap but cannot eliminate it by declaration.
3. Enhance residential, commercial, architectural and renovation pages with Garuda-approved project details: real location, scope, images, project status and client permission. Do not invent project results, ratings, prices, service coverage or delivery promises.
4. Review Google Business Profile and Bing Places for accurate business name, address, phone, opening hours, website and supported service area. Use genuine customer reviews, respond where authorized and add approved, accurately captioned project photographs.
5. Review Core Web Vitals, mobile layout, image weight, accessibility, working links and enquiry form usability. Set budgets after measuring actual field and laboratory data.

## AI discovery and trustworthy recommendations

- Make useful service facts easy for people and crawlers to find in server-delivered HTML: who Garuda serves, services offered, geographic scope, actual credentials, quote process, price assumptions and current contact details.
- Publish original project evidence and expert explanations. Each article should answer a distinct customer question, explain limitations and cite authoritative sources for regulations. Review numerical and technical claims with the responsible professional.
- Keep title, main heading, visible content, canonical URL and accurate structured data consistent. Structured data supports understanding and eligible search features; it does not force an AI answer or guarantee a rich result.
- Check robots rules, `noindex`, snippet directives and CDN access for search crawlers. Verify OpenAI's current crawler guidance before changing rules; search discovery, user-requested fetching and model training are separate choices. Do not add hidden instructions, keyword stuffing, mass-generated city pages or fake reviews.
- Use Bing AI Performance to record available cited pages and grounding queries; citation counts are not a ranking, lead count or proof of causation. Review Google Search Console's available AI reporting and organic search results. If doing manual AI checks, freeze a small set of representative local prompts, record date, region, provider and citations, and repeat over time; one answer is not a stable ranking.
- Do not publish private client information or use a project as proof without permission. Claims about credentials, guarantees, coverage and prices must be verified against current business records.

## Reporting and operating rhythm

Weekly: record completed changes, indexing issues, relevant Google/Bing queries and actual enquiries. Every 28 days: compare equal periods, group by service and location, and note page impressions, clicks, CTR, position and qualified leads. Review Bing AI citations separately. Establish numeric targets only after reliable tracking and sufficient baseline data; attribution is directional and search growth can take time.

## Website design improvements

Preserve Garuda's existing identity. Prioritize real project imagery with descriptive captions, consistent service-page structure, clear package comparison, readable mobile spacing, accessible navigation and a prominent consultation action matched to the service. Test on desktop and mobile with actual users and measure form completion and qualified enquiries; avoid a visual redesign that hides essential pricing or service details.

## References

- [Google: optimizing for generative AI search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Google: helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google: LocalBusiness structured data](https://developers.google.com/search/docs/appearance/structured-data/local-business)
- [Bing webmaster guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a)
- [Bing Search Performance](https://www.bing.com/webmasters/help/search-performance-c680da36)
- [Bing AI Performance](https://www.bing.com/webmasters/help/ai-performance-9f8e7d6c)
- [Bing IndexNow](https://www.bing.com/webmasters/help/indexnow-0z209wby)
