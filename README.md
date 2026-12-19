# CWS Lawn and Garden Care — Website

Static, SEO/GEO/AEO-optimised website for CWS Lawn and Garden Care, a family-run
lawn and garden business based in Willunga, South Australia, servicing the
Fleurieu Peninsula.

Built from the approved Claude Design mockup (`CWS Website.dc.html`), with real
client job photos sourced from the CWS Google Drive Photos folder.

## Pages

Clean, extensionless URLs. Each page is written as `<slug>/index.html`, so the
URL works on any static host without rewrite rules. Service pages are named for
the service only, with no suburb in the path.

| Page | URL | File |
|---|---|---|
| Home | `/` | `index.html` |
| Lawn Mowing | `/lawn-mowing/` | `lawn-mowing/index.html` |
| Acreage Mowing | `/acreage-mowing/` | `acreage-mowing/index.html` |
| Gardening & Pruning | `/gardening-pruning/` | `gardening-pruning/index.html` |
| Lawn Renovations | `/lawn-renovations/` | `lawn-renovations/index.html` |
| Weed Control & Block Slashing | `/weed-control-block-slashing/` | `weed-control-block-slashing/index.html` |
| About | `/about/` | `about/index.html` |
| Contact | `/contact/` | `contact/index.html` |
| Thank You (noindex) | `/thank-you/` | `thank-you/index.html` |

Assets and internal links are root-relative (`/css/…`, `/img/…`, `/about/`), so
the site must be served from the domain root.

## SEO / GEO / AEO features

- Unique, keyword-targeted `<title>` + meta description + canonical per page
- JSON-LD structured data on every page: `LocalBusiness` (with service areas,
  geo coordinates, opening hours), `Service`, `FAQPage`, `BreadcrumbList`,
  `WebSite`
- Open Graph + Twitter Card tags, `geo.region` / `geo.placename` meta
- Crawlable `<a>` navigation, semantic headings (one `<h1>` per page),
  descriptive image alt text with suburb names
- `sitemap.xml` + `robots.txt`
- Self-hosted fonts (preloaded), compressed images with intrinsic
  width/height, lazy loading below the fold — fast Core Web Vitals

## Structure

- `css/site.css` — global styles, font-faces, responsive nav
- `js/site.js` — hover/focus styling, mobile nav, quote modal, form states
- `img/` — optimised photos (client job photos + approved design imagery)
- `fonts/` — self-hosted Lato + Playfair Display (woff2)

## Forms (Sales Brain → GoHighLevel)

The quote modal and contact form post straight to Sales Brain, which puts each
lead into the client's GHL account (fields mapped, Lead Source set). There is no
GHL tracking script or form embed on the site.

- Every form: `action="https://app.salesbrain.com.au/api/lead/f4a6d8f4-2c7c-4f15-86bc-b5cafffd96fb"`,
  `method="post"`, `enctype="multipart/form-data"`.
- Fields (unchanged): `full_name`, `phone`, `email`, `service_needed`,
  `property_address`, `property_size`, `job_notes`, plus hidden
  `source_page` (the page path), `redirect`
  (`https://www.cwslawnandgardencare.com.au/thank-you/`) and the honeypot
  `_hp_url` (off-screen, never filled by people).
- Forms submit natively (nothing calls `preventDefault`); `js/site.js` keeps a
  `sessionStorage` copy so `/thank-you/` can show what was sent.
- `/thank-you/` (noindex, excluded from the sitemap) greets by first name from
  `?name=` or the `sessionStorage` copy, summarises the request, then strips the
  query from the URL/history.

## Analytics

Google Analytics 4 (`G-7HGM7N8B83`) loads via the standard gtag.js snippet,
placed high in the `<head>` of all nine pages so the pageview fires before the
rest of the document. `/thank-you/` is included, so quote submissions can be
tracked as a destination conversion on that path.

The canonical domain is set to `https://www.cwslawnandgardencare.com.au` —
update `BASE` references in the HTML head, `sitemap.xml` and `robots.txt` if
the site is deployed to a different domain.
