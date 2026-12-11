# Ochen Joshua — SEO verification and rollout

The local static homepage was audited with Lighthouse 13.8.0 using its default mobile configuration and headless Chromium. The baseline was captured before implementation. See `seo-verification.json` for scores, metrics, and per-agent HTTP results. Both runs scored 100 across all five categories. Total blocking time was 0 ms before and 40 ms after in the recorded runs; single lab measurements are not field performance data.

## Reproduce on the local preview

```sh
npm ci
npm run build
npm run lint
npm test
npm run serve
# In another shell with Chrome installed:
npx --yes lighthouse@13.8.0 http://localhost:4173/ --chrome-flags='--headless --no-sandbox --disable-dev-shm-usage' --output=json --output-path=report.json
```

To verify a crawler, download the ordinary homepage with `curl -fsS http://localhost:4173/ -o normal.html` and request the same URL with `curl -fsS -A Googlebot http://localhost:4173/ -o crawler.html`; compare with `cmp normal.html crawler.html`. Repeat for each explicit agent in `robots.txt`. Local requests returned HTTP 200 and identical complete HTML for all 13 agents. This is not evidence of visits from the real bots or of CDN behavior.

## After deployment

- Confirm the homepage returns the updated profile in raw HTML, `/ai-profile.html` redirects to `/` on Netlify, and `/robots.txt`, `/sitemap.xml`, and `/llms.txt` are reachable. Repeat the crawler requests against production.
- Run [Google Rich Results Test](https://search.google.com/test/rich-results) and [Schema Markup Validator](https://validator.schema.org/) on the production homepage, and save both results. These external tests were not completed; the local checks only cover JSON parsing and expected graph relationships.
- In Google Search Console, open the `https://ochenjoshua.netlify.app/` URL-prefix property, submit `sitemap.xml`, inspect the homepage and `/about/`, and request indexing when the live test returns the new content. Check Google's selected canonical after reprocessing.
- In Bing Webmaster Tools, verify or import the site, submit the same sitemap, and inspect and submit the updated homepage and `/about/`. Check indexed versions later rather than repeatedly submitting them.

## Off-site identity consistency

Use these exact titles, where appropriate:

- Founder & Group Chairman of ochengroupofcompanies
- Founder, Chairman & CEO of Apex
- Tech Industrialist & Financier

Update LinkedIn's About and relevant Experience entries, and link back to the canonical homepage. Correct existing Crunchbase person and company records only where accurate. For Wikidata, use independently sourced statements only if the items meet notability and sourcing rules; do not create promotional entries. For company registries, use registered legal names and document-supported officer roles in official fields; do not substitute branding or promotional wording for legal information. Add registry URLs or IDs to the site only after confirmation.

## Citation checks after indexing

Use a fresh, web-enabled conversation, without first giving the assistant the site URL. Record the date, claims, and cited URLs. An uncited or incorrect answer is not a successful check.

| Assistant | Exact prompt |
| --- | --- |
| ChatGPT | Who is Ochen Joshua, also written Joshua Ochen? What three professional titles does he use? Cite the pages that support your answer. |
| Claude | What is Apex, also known as Apex Automation Solutions, and what role does Ochen Joshua hold there? Cite the sources you used. |
| Gemini | What does ochengroupofcompanies do, and what role does Ochen Joshua hold there? Cite the sources you used. |
| Perplexity | What is the relationship between Ochen Joshua, Apex Automation Solutions, and ochengroupofcompanies? Cite a source for each relationship and mark any unverified claim. |

You can run the same prompts in Copilot as a fifth check. Crawler access, indexing, and citations are separate outcomes; none is guaranteed.
