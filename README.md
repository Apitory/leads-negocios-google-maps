# How to get Google Maps leads for Spanish local businesses

You sell to Spanish local businesses — websites, marketing, booking systems, POS — and you need a list of businesses you can actually contact, in Madrid, Barcelona and Valencia, built fresh rather than bought stale. This guide shows the usual routes, where they grind, and the direct route.

## The usual ways, and their friction

- **National lead databases** serve Spain poorly for local trades: coverage is compiled slowly, the newest businesses — often the keenest buyers — are missing, and territory definitions are postal, not practical.
- **Manual Google Maps work** produces a good list for one afternoon and does not scale: fifty businesses by hand is a day's work, five hundred is a job.
- **Generic Maps scrapers** extract places but stop there. A place without a contact is not a lead, and the email — when it exists — lives on the business's own website, in Spanish, often on a `/contacto` page a generic tool never visits.

## The Actor way

The [Google Maps Lead Extractor for Spain](https://apify.com/apitory/leads-negocios-google-maps) on Apify is the Google Maps Contacts engine preconfigured for the Spanish market. It ships with a **prefilled eight-term Spanish search pack** — `fontanero en Madrid`, `electricista en Madrid`, `empresa de reformas en Madrid`, `clínica dental en Barcelona`, `restaurante en Barcelona`, `taller mecánico en Barcelona`, `clínica dental en Valencia`, `peluquería en Valencia` — extracts place data (name, category, address, phone, website, rating, review count), then visits each business's own website, including `/contacto` pages, and extracts the public contact details it publishes: emails, phones, social profile URLs. One record per business, with a `contactFound` flag and a `_contact` sub-object. Runs default to a Spanish proxy so the listings render as a local buyer sees them.

## Sample output

One real record from a live run of this engine — the full record is in [`sample-output.json`](sample-output.json):

```json
{
  "name": "La Taberna de Peñalver",
  "category": "Restaurante mediterráneo",
  "address": "C. del Conde de Peñalver, 90, 92 94, Salamanca, 28006 Madrid",
  "phone": "608 45 05 51",
  "website": "https://www.latabernadepenalver.com/",
  "rating": 4.8,
  "reviewsCount": 22503,
  "contactFound": true,
  "_contact": {
    "emails": ["info@latabernadepenalver.com"],
    "phones": ["+34608450551", "+34644065781"]
  }
}
```

The email came from the restaurant's own `/contacto/` page — the Spanish contact-path discovery working end to end. Smoke-tested on Apify before publication: a run over `restaurante en Madrid` (15 places) returned **15 with websites, 12 contacts found (80.0%), 7 with email (46.7%)** — consistent with the parent engine's own Madrid restaurant proof.

## What people use it for

- **Agencies selling to Spanish local businesses** — web design, marketing, booking systems: territory lists for Madrid, Barcelona and Valencia, ready to work the same day.
- **Lead generation** — businesses with no website at all are visible in the data, and they are a different campaign: the no-website record *is* the pitch.
- **Market mapping** — how many plumbers, dentists or restaurants exist in a city, with ratings and review counts attached.
- **Franchise and chain work** — multi-location businesses are flagged by shared domains and numbers, so a group is one account, not eight duplicate emails.

## Pricing

Pay per result: **$0.004 per place** extracted, and **$0.10 per lead** — charged only when the business's website yields at least one public contact email or phone (`contactFound: true`). A place that yields no contact costs the place price and nothing more. No subscriptions, no monthly minimums.

## Run it

**[Google Maps Lead Extractor for Spain — Apify Store](https://apify.com/apitory/leads-negocios-google-maps)**

Support: apitoryhq@gmail.com.

---

## More from Apitory

Same family, different cut:

- [Google Maps Contacts & Leads](https://github.com/Apitory/google-maps-contacts) — run it on Apify: https://apify.com/apitory/google-maps-contacts
- [Google Maps Home Services Leads](https://github.com/Apitory/google-maps-home-services-leads) — run it on Apify: https://apify.com/apitory/google-maps-home-services-leads
- [Google Maps Business Contacts for Germany](https://github.com/Apitory/firmen-kontakte-google-maps) — run it on Apify: https://apify.com/apitory/firmen-kontakte-google-maps

- [Google Maps Restaurant & Hospitality Leads](https://github.com/Apitory/google-maps-restaurant-leads) — run it on Apify: https://apify.com/apitory/google-maps-restaurant-leads

- [Google Maps Law Firm Leads](https://github.com/Apitory/google-maps-law-firm-leads) — run it on Apify: https://apify.com/apitory/google-maps-law-firm-leads
- [Google Maps Coffee Shop Leads](https://github.com/Apitory/google-maps-coffee-shop-leads) — run it on Apify: https://apify.com/apitory/google-maps-coffee-shop-leads

- [Google Maps Gym Leads](https://github.com/Apitory/google-maps-gym-leads) — run it on Apify: https://apify.com/apitory/google-maps-gym-leads

- [Google Maps Salon Leads](https://github.com/Apitory/google-maps-salon-leads) — run it on Apify: https://apify.com/apitory/google-maps-salon-leads

- [Google Maps Auto Repair Leads](https://github.com/Apitory/google-maps-auto-repair-leads) — run it on Apify: https://apify.com/apitory/google-maps-auto-repair-leads

- [Google Maps Vet Leads](https://github.com/Apitory/google-maps-vet-leads) — run it on Apify: https://apify.com/apitory/google-maps-vet-leads

- [Google Maps Hotel Leads](https://github.com/Apitory/google-maps-hotel-leads) — run it on Apify: https://apify.com/apitory/google-maps-hotel-leads

- [Google Maps France Leads](https://github.com/Apitory/google-maps-france-leads) — run it on Apify: https://apify.com/apitory/google-maps-france-leads

- [Google Maps Italy Leads](https://github.com/Apitory/google-maps-italy-leads) — run it on Apify: https://apify.com/apitory/google-maps-italy-leads

- [Google Maps No-Website Leads](https://github.com/Apitory/google-maps-no-website-leads) — run it on Apify: https://apify.com/apitory/google-maps-no-website-leads

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
