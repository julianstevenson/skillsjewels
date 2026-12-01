# SkillsJewels — website

Marketing site for SkillsJewels: the bridge between tertiary education and the rest of the system — employment services, industry, and the products in between.

The site is organised into **Industries** (who SkillsJewels works with) and **Services** (what it does), plus About and Contact:

- **Industries:** Employment Services (the original, most developed proposition), Tertiary Education and Digital.
- **Services:** Product Strategy, Product Development and Advisory Services.

Employment Services background: around 800,000 people sit on employment services caseloads across Workforce Australia, Inclusive Employment Australia, RAES and Transition to Work. That population is overwhelmingly equity-relevant, and almost none of it is counted toward the Universities Accord's tertiary attainment and equity targets. SkillsJewels makes public tertiary providers into operational, claimable training partners inside the reformed system, and gets the resulting enrolments recorded where the targets are measured.

Static pages, no build step, no backend beyond a hosted form relay.

---

## What's in here

| Path | What it is |
|---|---|
| `index.html` | The homepage: "Product thinking for the systems that train people, employ them and equip them", with a proof line and named product experience, then "Where we work" with Industries and Services card rows linking out, and a general enquiry form. Site entry point. |
| `about.html` | About SkillsJewels: why it exists, how it works, and the three industries. Draft copy, `noindex` |
| `contact.html` | The general enquiry form as a page of its own, with subject "SkillsJewels — Contact page enquiry". The default CTA target for pages without their own form |
| `employment-services.html` | The Employment Services proposition — hero, the gap, the four-step model (Translate, Package, Connect, Count), enquiry form. This was the original `index.html`, renamed when the site went multi-page. |
| `tertiary-education.html` | The Tertiary Education industry page: the Lifelong Learning Growth advisory for universities and TAFEs. Keeps the Industry template's frame (breadcrumb, photo hero with the three deliverables as the evidence panel, `#why` with Discover, Map, Design, Decide, `#related`, enquiry form) and adds the framework between `#why` and `#related`: `#value-chain` (13 stages), `#opportunity` (scoring model), `#models` (four operating models), `#focus` (three focus areas), `#lenses` (higher education vs TAFE) and `#engagement` (12 weeks, Opportunity Snapshot). Source: the "Lifelong Learning Growth: Tertiary Advisory Framework" Google Doc (December 2026). |
| `digital.html` | The Digital industry page: product strategy, teams and operating models for tech businesses. Draft copy, `noindex` |
| `product-strategy.html`, `product-development.html`, `advisory-services.html` | The three Services pages, for any organisation, on the same template. Section 4 reads "When you need this" / "How the engagement runs". Draft copy, `noindex` |
| `workforce-development.html`, `product-consulting.html` | Redirect stubs to `tertiary-education.html` and `product-strategy.html`. Their content was folded into those pages |
| `SkillsJewels Flier.dc.html` | A one-page A4 flier for the Employment Services proposition, built to print or export to PDF. Still carries the export filename — see Deploying |
| `sitemap.xml` | Lists the indexable pages (home, Employment Services, Tertiary Education, Contact, and Workforce Development until it's redirected). `product-consulting.html` is left out while it's `noindex` |
| `robots.txt` | Allows all crawlers, points at `sitemap.xml` |
| `assets/` | Logo SVGs — horizontal lockup and mark, each in standard and reversed |
| `_ds/industry-…/` | The "Industry" design system the pages were generated against: `styles.css`, token manifest, lint config |
| `site-chrome.js` | Shared nav, footer and Google Analytics (GA4) setup for every page. See Navigation and Analytics |
| `site.css` | Styles for the shared nav and footer only |
| `privacy.html` | Privacy notice: what GA4 and the enquiry form collect. `noindex`, not in the sitemap |
| `support.js` | Claude Design runtime — parses the `<x-dc>` template and its logic block, renders via React |
| `doc-page.js` | Paged-document shell used by the flier for A4 pagination |
| `uploads/logo-….zip` | Original logo delivery (PNG + SVG in all variants, including stacked lockups not used on the site) |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Stops Jekyll eating the `_ds/` folder |

### Navigation

Every page shares one nav and one footer, rendered by `site-chrome.js` into two placeholders: `<div id="site-nav">` right after `<body>`, and `<div id="site-footer">` right after `</x-dc>`. Both sit outside `<x-dc>` because `support.js` swaps `<x-dc>` for a React root. Their styles are in `site.css`, the one shared stylesheet, which covers the chrome only.

The nav has an Industries dropdown, a Services dropdown, About and Contact, plus the logo (home) and a CTA. The CTA's target comes from each page's `data-cta-href` (`#enquire`, `#contact`, or `contact.html`). Pages that don't exist yet are listed with a "Soon" badge and aren't clickable. Edit the `MENU` object in `site-chrome.js` to add one. At ≤900px the links collapse behind a Menu button. At ≤560px the CTA shortens to "Book a call".

The footer is a Sapphire band with brand, Industries, Services and Company columns, then an Acknowledgement of Country, the copyright line and a Privacy link. Each page's old one-line footer is now an `<aside class="sj-page-note">` that holds only the page's own note, such as the figures source.

`uploads/` is an export leftover, but worth keeping — it holds the stacked lockups and the PNG sizes down to 16px, which the site itself doesn't use but a favicon or deck will.

---

## Running it locally

The pages fetch React, Babel and Google Fonts at runtime, so open them over HTTP rather than double-clicking:

```bash
python3 -m http.server 8000
```

Then go to `http://localhost:8000/`. The flier is at `http://localhost:8000/SkillsJewels%20Flier.dc.html` until it is renamed.

You need a network connection for a correct render. `support.js` pulls React 18.3.1, ReactDOM and Babel standalone from unpkg, and every page pulls Public Sans and Source Serif 4 from Google Fonts. Offline, the type falls back to Arial/Georgia and the enquiry forms stop working.

To produce a PDF of the flier: open it, print, A4, no margins, background graphics on.

---

## Deploying to GitHub Pages

Served from the branch root. Three things matter here — the first is done, the other two are not.

**1. `.nojekyll` at the repository root — done, leave it there.** GitHub Pages runs Jekyll by default, and Jekyll skips any directory starting with an underscore, which is the entire `_ds/` design system folder. Delete this file and the site deploys with no stylesheet and no design tokens.

**2. The flier still has its export filename.** The Employment Services page was renamed first (to `index.html`, later renamed again to `employment-services.html` when the site went multi-page); the flier never was. It sits at `SkillsJewels Flier.dc.html`, so it is only reachable through a URL with `%20` in it, and nothing on any page links to it. Asset paths are relative and no page links to another, so renaming is safe:

```bash
git mv "SkillsJewels Flier.dc.html" flier.html
```

Update the file table above when this is done.

**3. `CNAME` currently reads `www.julianstevenson.com`.** The site serves off the personal domain, not `skillsjewels.com.au`. That is fine while the thing is still being built. Change it before the URL goes to a TAFE, university or DEWR audience — the page shows a `@skillsjewels.com.au` contact address, and the mismatch reads as unfinished.

---

## The enquiry form

Three of the four pages carry their own copy of this form (`index.html`, `employment-services.html`, `workforce-development.html`); `product-consulting.html` has a plain `mailto:` link instead. Each posts to [Web3Forms](https://web3forms.com), which relays submissions to an inbox. There is no backend and nothing is stored in the repo.

Four hidden inputs sit at the top of the `<form>`:

| Field | What it does |
|---|---|
| `access_key` | The Web3Forms key. Public by design — it is visible in page source and cannot be kept secret |
| `subject` | Subject line on the relayed email |
| `from_name` | Sender name on the relayed email |
| `botcheck` | Honeypot. Hidden with `display: none`, so bots tick it and people never see it |

The handler in each page's `<script type="text/x-dc">` block serialises the form to JSON, POSTs it to `https://api.web3forms.com/submit`, and only flips the `sent` flag once the API confirms success. On failure it re-enables the button and reveals the `#enquiry-error` message. Field names are shared where the fields exist (`name`, `institution`, `email`, `scope`, `notes` on all three; `role` on `employment-services.html` and `workforce-development.html` only — the homepage form is lighter). The `subject` hidden input and the `scope` dropdown's option wording differ per page, so a submission's origin page is identifiable from the subject line even though all three land in the same inbox.

Two things that are easy to get wrong:

- **The key sets the destination, not the page.** The `hello@skillsjewels.com.au` in the footer is display text. Submissions go to whichever inbox the access key was registered against. Changing the address shown on the page does not change where mail lands.
- **The free tier keeps no copy.** 250 submissions a month, no dashboard, and submissions are dropped after 30 days. The email is the only record, so if it lands in spam it is gone.

Send one test submission from the live domain after any change to the form or the key, and confirm it arrives.

---

## Editing

The pages carry their styling inline and override the Industry design system's tokens in a `<style>` block in each `<helmet>`. If you change a colour, change it in every page, plus `site.css` for the nav and footer. Page content doesn't share a stylesheet. The nav and footer are the exception, see Navigation, above.

Brand values used across all four pages:

| Role | Name | Hex |
|---|---|---|
| Primary — headings, CTAs, dark section | Sapphire | `#1B3A5C` |
| Background | Chalk | `#F7F5F0` |
| Links and secondary emphasis | Amethyst | `#5B3A73` |
| Data highlight (the 80% figure) | Emerald | `#0B5D3B` |
| Headline type | Source Serif 4 | 600 weight |
| Body, forms, data | Public Sans | — |

These follow the SkillsJewels brand guidelines. Public Sans is the same family used across Australian government digital services, which is deliberate for a DEWR/ATEC and TAFE audience.

The `.blueprint` class with its four `<i class="corner">` children comes from the Industry design system — square corners, hairline border, registration marks. Don't round them and don't drop the corner marks.

### Responsive layout

Every page sets layout in inline `style` attributes, and inline styles beat class rules. So the responsive behaviour in each page is a set of `@media` blocks in its own `<helmet>` `<style>` that override `sj-`-prefixed classes with `!important`. Two breakpoints:

| Width | What changes |
|---|---|
| ≤900px | Two-column sections collapse to one; padding and heading sizes come down |
| ≤560px | Paired form fields stack, CTAs go full width, inputs go to 16px so iOS doesn't zoom the page on focus |

The shared nav and footer have their own breakpoints at the same widths, in `site.css` (see Navigation, above).

If you add a new two-column section, give its wrapper `class="sj-split"` or it will stay two-column on a phone. If you add a fifth page, its `<style>` block needs the same three rule sets (`sj-split`/`sj-section`/`sj-hero` at ≤900px, the ≤560px block) or it won't behave like the rest of the site.

The flier is deliberately not responsive. It is an A4 print artefact, not a page anyone reads on a phone.

---

## SEO

Each page carries its own `<title>`, meta description, canonical link, Open Graph/Twitter card tags and JSON-LD structured data, all in the real `<head>` above `<script src="./support.js">`, not inside `<helmet>`. That's deliberate: `<helmet>` content is compiled into the document by `support.js` after the page's JS runs, but link-preview crawlers (Facebook, LinkedIn, Slack) don't execute JavaScript, so anything meant to control how a shared link looks has to already be in the HTML the server sends.

| Page | Robots | In sitemap.xml | Why |
|---|---|---|---|
| `index.html` | `index, follow` | Yes | |
| `employment-services.html` | `index, follow` | Yes | |
| `tertiary-education.html` | `index, follow` | Yes | |
| `contact.html` | `index, follow` | Yes | |
| `digital.html`, `product-strategy.html`, `product-development.html`, `advisory-services.html`, `about.html` | `noindex, follow` | No | Draft copy awaiting approval. Flip the robots tag and add to the sitemap together |
| `privacy.html` | `noindex, follow` | No | Legal boilerplate |
| `workforce-development.html`, `product-consulting.html` | `noindex, follow` | No | Redirect stubs |

**Structured data.** The home page declares the `Organization` (with `"@id": "https://www.julianstevenson.com/#organization"`). Every other page has a `BreadcrumbList` and a `WebPage`, `AboutPage` or `ContactPage` that points back to it. Services pages also declare a `Service`. Check a page with Google's [Rich Results Test](https://search.google.com/test/rich-results) after changing its JSON-LD.

**Share images.** The home page uses `assets/share.jpg`, a 1200×630 crop of the hero photo. Every other page uses `assets/share-brand.jpg`: 1200×630, Sapphire, reversed lockup, tagline and blueprint corners. It was rendered from an HTML mock-up with headless Chrome. Industry pages will switch to crops of their own hero photos once they have them.

**noscript fallback.** Each page repeats its h1 and intro in a `<noscript>` block after `#site-nav`, so crawlers that don't run JavaScript still see the page's core text.

**Redirects.** GitHub Pages can't do server-side redirects, so `workforce-development.html` and `product-consulting.html` are stubs. Each is `noindex`, with a canonical pointing at its new page, a zero-second meta refresh, and `location.replace` to keep any `#anchor`.

Every page's canonical/OG URL, plus `robots.txt` and `sitemap.xml`, point at `https://www.julianstevenson.com/…` and carry a `TODO` comment to that effect — see the CNAME item under Known outstanding in `CLAUDE.md`. When the domain changes, all of these need updating together, not just `CNAME`.

### Google Search Console setup

Not done yet. It needs the site owner's Google account. If the domain is moving to `skillsjewels.com.au`, do that first, so Search Console doesn't build its history on the old one.

1. In [Search Console](https://search.google.com/search-console), add a property. **Domain** (verified by a DNS TXT record) covers every subdomain and protocol. **URL prefix** (`https://www.julianstevenson.com/`) can instead be verified with an HTML meta tag. For that, paste the `google-site-verification` tag into `index.html`'s real `<head>`, not `<helmet>`, and push.
2. Submit `https://www.julianstevenson.com/sitemap.xml` under Sitemaps.
3. Link the property to the GA4 property (Search Console Settings → Associations), so search queries show in GA4.
4. Use URL Inspection → Request indexing for the home page, Employment Services, Tertiary Education and Contact.
5. When a draft page is approved and flipped to `index`, add it to `sitemap.xml` and request indexing for it.

---

## Analytics

Google Analytics 4 is set up once, in `site-chrome.js`, so it reaches every page that loads that script.

- **Measurement ID:** the `GA_MEASUREMENT_ID` constant at the top of `site-chrome.js`. While it reads `G-XXXXXXXXXX`, gtag.js is not loaded and events only go to a local `dataLayer`.
- **Consent:** Consent Mode v2 defaults. `analytics_storage` is granted, while `ad_storage`, `ad_user_data` and `ad_personalization` are denied. Google Signals and ad personalisation are off.
- **Events:**

| Event | Fires when | Parameters |
|---|---|---|
| `generate_lead` | Web3Forms confirms an enquiry (each page's form success branch calls `window.sjTrack`) | `form_page`, `scope` |
| `cta_click` | A primary CTA is clicked: nav, footer or in-page | `cta_location`, `link_text` |
| `nav_click` | A nav or footer link is clicked | `menu`, `link_text` |
| `contact_email_click` | A `mailto:` link is clicked | `form_page` |

Mark `generate_lead` as a key event in the GA4 admin so enquiries count as conversions. To check that events arrive, use GA4's DebugView with the Google Analytics Debugger extension, or run `dataLayer` in the browser console.

---

## Figures used on the site

The headline `800,000+` is the combined caseload across the four main contracts. Indicative composition:

| Contract | Approximate caseload |
|---|---|
| Workforce Australia | ~600,000 |
| Inclusive Employment Australia (formerly DES) | ~200,000 |
| Transition to Work | Youth cohort, many early school leavers |
| Remote Australia Employment Services | Remote participants, majority Aboriginal and Torres Strait Islander |

Workforce Australia and IEA carry the bulk of the number. TTW and RAES are smaller but matter disproportionately to the equity argument — they are precisely the cohorts the Accord's parity target is aimed at, and the ones least well served by a campus-attendance model.

Attainment and equity targets are from the Australian Universities Accord Final Report (2024): 80% of working-age Australians holding a tertiary qualification by 2050, and parity in participation for underrepresented groups.

Update the caseload figures against current DEWR reporting before the site is used in front of a government or provider audience, and keep the footer source note in step with whatever the numbers become.

**Tertiary Education figures are as at December 2026.** The National Planning Level (295,000 for 2027), Managed Growth Funding from 1 January 2027 and Free TAFE (at least 100,000 places a year from 2027) come from the Department of Education and DEWR, cited in the page note. The 85%+ completion aim and the 35/30/20/15 scoring weights come from the advisory framework and are indicative. Refresh them before the page goes in front of a university or TAFE audience, and keep the page note in step.

---

## Status

**Public repository.** Anyone can clone it. Nothing in the tree is sensitive — the Web3Forms access key is public by design and there are no credentials here — but this should be a deliberate choice rather than a default. To change it: Settings → General → Danger Zone → Change visibility. Note that a private repository needs GitHub Pages on a paid plan to keep serving.

Content and design generated with Claude Design; figures and positioning are SkillsJewels' own.
