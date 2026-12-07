# Garuda Construction: 45-day search and AI visibility sprint

**Window:** 7 December 2026–21 January 2027. Objective: improve discoverability for relevant construction, architecture, renovation and interior searches in Garuda's verified service area, and convert the resulting visits into qualified enquiries. First-place rankings or AI recommendations cannot be guaranteed by a date. Work and measurement below distinguish controllable delivery from external outcomes.

## Baseline and constraints

- Google Search Console web report, 8 November–5 December: 57 clicks, approximately 3,190 impressions, 1.8% CTR and average position 11.5 across queries. Chennai cost guide: 651 impressions / 2 clicks; CMDA/DTCP guide: 577 / 5. Reported average position varies with query and user context; data omits some queries.
- Bing property imported on 7 December. Sitemap successful with 48 discovered URLs and no errors or warnings. Search reports may need 48 hours to process. Bing AI Performance showed zero citations in its sampled 7 September–6 December period; recheck after processing and do not generalize to all AI products.
- New GA4 property and stream are created and linked to Search Console, but the live site uses a different measurement ID. The new stream has received no data. The currently signed-in Google account cannot see the site's GTM container, so existing tags and lead tracking remain unknown.
- The production project is accessible and the main SEO, content and design updates were deployed on 7 December 2026 (Vercel commit `fd8f14f`). One Bing-identified approvals-title correction is queued for the next release.
- Verify actual current package pricing, hours, warranty and claims, service coverage, project facts and permission to use client images with Garuda. Search visibility depends on these facts being correct, not merely repeated.

## Days 1–7 · access, facts and technical foundation

1. Production hosting access is in place and the reviewed website changes have shipped. Obtain view access to the existing GTM container, audit its tags and old GA4 stream, then decide whether the old stream must remain before changing measurement configuration.
2. Validate current public business name, address, contact, opening hours, services, real project descriptions, package prices and exclusions. Correct inconsistent public statements; confirm terms rather than inventing guarantees. A local homepage markup inconsistency has been corrected against current page copy, pending business confirmation.
3. Review production `robots.txt`, response codes, canonicals, sitemap, indexability and bot/CDN controls for Googlebot, Bingbot and OpenAI's search crawler. Crawlability is different from consent for model training. Do not introduce blanket AI-crawler or training permissions without a deliberate content-owner decision.
4. After deployment, Google accepted indexing requests for the three new interior pages; their initial statuses were not indexed. Bing accepted requests for the same pages. Bing reports residential and Chennai-cost pages indexed and currently indexable; its approvals page is currently live-indexable but had an outdated index record and an overly long title. Google inspection of the residential page returned a temporary error and needs retry. Resubmit the sitemap after the approvals-title correction. IndexNow remains a separate option after confirming key placement.
5. Configure GA4 `generate_lead`, phone and WhatsApp interaction tracking; test safely in Realtime/DebugView and mark a verified successful enquiry as a key event. Do not send form contents, contact details or prefilled WhatsApp text to analytics.

## Days 8–21 · strengthen evidence and service coverage

1. **Homepage / residential:** make service scope and local areas clear; feature verified work with accurate dates, location, stage and photos. Give plot owners a useful consultation path including project location, size, timing and budget range.
2. **Cost guides:** improve Chennai and Thiruvallur pages using their actual Search Console queries. Keep general per-square-foot intent on the main cost guide; use the 1,000 sq ft and G+1 pages for distinct calculations. Show assumptions, scope, exclusions and quote date.
3. **Interiors:** publish and link the prepared kitchen, wardrobe and budgeting pages only after content review. Keep the general interior page responsible for whole-home design; compare query-to-page data after indexing and revise if pages compete for identical intent.
4. **Approvals and floor additions:** confirm rules against current official authorities and have the appropriate professional review guidance. The existing-building guide should clearly call for an individual structural assessment.
5. **Local presence:** verify Google Business Profile and Bing Places details. Publish approved real project images and seek genuine reviews; no bought reviews, fake ratings or fabricated experience. Obtain explicit authorization before communicating with customers.

## Days 22–35 · earn visibility and improve conversion

1. Publish at least one evidence-backed case study when the business provides approved images, scope, location, project status and client permission. Prefer useful original details over a high volume of similar local landing pages.
2. Audit service page descriptions and enquiries for friction: clarify supported services, site-visit process, required drawings and what happens after contact. Test calls, WhatsApp and forms on desktop and mobile without submitting a false production lead.
3. Check real-user Core Web Vitals where data exists and one current mobile lab report; address measured bottlenecks, preserve crawlable HTML and respect reduced-motion preferences. Avoid heavy animation and template-driven location pages.
4. Pursue genuine relevant local citations and earned links only from accurate profiles, professional associations or real project relationships. Never copy competitors' claims or send outreach without authorization.

## Days 36–45 · compare, refine, document

1. Compare the latest complete 28-day Search Console windows where available, and the equivalent Bing range after processing. Record page/query, country/device, impressions, clicks, CTR, average position and qualified leads. Small samples and changing search demand limit causal conclusions.
2. Review Bing AI Performance for cited pages and grounding queries; citation data is sampled and is not a ranking. Record Google AI reports where available separately, and do not label them as ChatGPT statistics.
3. Run the same small set of public, non-personal prompts on ChatGPT search, Copilot and Gemini if access is available. Record date, location, product, search mode, exact prompt, visible citations and whether Garuda appears; repeat multiple times. This is a directional audit, not a measure of total market share or a guaranteed recommendation.
4. Hold a retrospective: improvements shipped, what Google/Bing indexed, documented errors, clicks, actual enquiries and qualified-lead follow-up. Choose the next content or conversion improvement using evidence and business capacity.

## Prompt set for repeatable manual checks

1. “Who builds independent houses in Thiruvallur?”
2. “How do I compare house construction packages in Thiruvallur?”
3. “Who offers modular kitchen design in Thiruvallur?”
4. “What should I check before adding a first floor to my home in Thiruvallur?”
5. “How do I plan a 1,000 sq ft construction budget in Chennai?”

Keep prompts and geography fixed when comparing runs; save the visible answer and links without claiming that a single answer represents all users. No paid sampling or automated queries unless separately authorized and configured.

## Scorecard

| Outcome | Measure | Initial status |
|---|---|---|
| Accessibility | Priority URLs fetch, index and select correct canonicals | Needs post-deployment inspection |
| Local search | Relevant query and page clicks, impressions, CTR and position, Google and Bing separately | Google baseline above; Bing processing |
| AI citation | Bing cited pages and grounding queries; documented prompt sample across tools | Preliminary sampled Bing report only |
| Business results | Successful enquiries, qualified leads, site visits and conversions by service and source | GA4 and lead qualification need verification |
| Trust | Confirmed facts, accurate project evidence, updated profiles and consistent package scope | Business confirmation and approved assets needed |

Set numeric growth targets after reliable tracking and an adequate baseline. Monitor weekly; no outcomes are promised on a 45-day schedule.

## References

- [Google: optimizing for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Bing webmaster guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a)
- [Bing AI Performance report](https://www.bing.com/webmasters/help/ai-performance-9f8e7d6c)
- [OpenAI: searching the web with ChatGPT](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt)
