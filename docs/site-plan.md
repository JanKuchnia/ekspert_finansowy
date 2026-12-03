# Site plan: Marcin Nowak, ekspert finansowy (Kraków)

Based on `docs/brand.md` and `docs/research.md`. Business type: local service (solo advisor, single office). Style: soft/warm. Language: Polish, "Pan/Pani".

Rule for every page: anything not in research.md "Client-confirmed" renders as `[CONFIRM: ...]`. No rates, no RRSO, no ratings, no testimonials, no KNF/network claims.

## 1. Strategy in three lines

1. One intent per page: 3 service pages (hipoteka, firma, gotówka) + trust pages + a small guide section.
2. Local signal comes from one real office (Czyżówka 16/205), not from city/district doorway pages. A solo advisor with one address does not need them.
3. The main conversion is a phone call or meeting request. Every page ends with the same CTA block.

## 2. URL structure

```
/                               Home
/kredyt-hipoteczny/             Service: mortgages
/kredyt-firmowy/                Service: business loans
/kredyt-gotowkowy/              Service: cash loans
/jak-pracuje-doradca/           Process: how cooperation works
/o-mnie/                        About Marcin Nowak (portrait, background)
/kontakt/                       Phone, address, hours, map, form
/poradnik/                      Guide hub
/poradnik/<slug>/               6 launch articles (below)
/polityka-prywatnosci/          Required
/polityka-cookies/              Required if any non-essential cookies
/opinie/                        LATER, only with real client-supplied reviews
```

Flat URLs, lowercase, no diacritics, trailing slash, max 2 levels. Internal links: every service page links to the process page, the relevant guide articles and /kontakt/. Every guide article links to its service page.

## 3. Page specs

| Page | Primary query (hypothesis, no volume data yet) | Content | Schema |
|---|---|---|---|
| Home | doradca kredytowy Kraków / ekspert finansowy Kraków | Hero (H1 with name + "ekspert finansowy, Kraków"), 3 service cards, 3-step process, portrait + 2 lines about him, hours/address/phone strip, CTA | `ProfessionalService` (name, address, phone, hours, areaServed Kraków), `WebSite` |
| Kredyt hipoteczny | kredyt hipoteczny Kraków, doradca hipoteczny Kraków | Who it is for (first home, refinancing, plot/build `[CONFIRM: which he handles]`), what he does for the client, documents checklist, how a meeting goes, links to guides | `Service`, `BreadcrumbList` |
| Kredyt firmowy | kredyt dla firm Kraków, finansowanie firmy | Same structure: sole traders vs companies, typical purposes (equipment, working capital, vehicles `[CONFIRM]`), documents, process | `Service`, `BreadcrumbList` |
| Kredyt gotówkowy | kredyt gotówkowy Kraków, doradca kredytowy | Same structure; plain, no urgency language; consolidation `[CONFIRM]` | `Service`, `BreadcrumbList` |
| Jak pracuje doradca | jak działa doradca kredytowy | Steps: call, meeting, document check, offer comparison `[CONFIRM: banks/partners]`, application, support to signing. How he is paid: `[CONFIRM]`, do not state until client confirms | `BreadcrumbList` |
| O mnie | Marcin Nowak ekspert finansowy Kraków | Portrait (`assets/marcin-nowak.png`, card size only), background, approach in his words, firm/network disclosure `[CONFIRM]`, KNF/registration number `[CONFIRM]` | `Person` (+ `worksFor` only once confirmed) |
| Kontakt | (navigational) | `tel:691661190` button, address, hours pon-pt 9-18, embedded map (click-to-load for privacy), short form (name, phone, topic, consent) | `ContactPage` |
| Poradnik hub | (topical hub) | Short intro, list of articles grouped by 3 topics | `CollectionPage` |

Hours, phone and address must match exactly everywhere (footer, contact, schema, Google Business Profile). Email, website sameAs and social links are omitted until supplied.

## 4. Guide articles (launch set of 6, 2 per service)

Informational, evergreen, no figures that go stale. Each 900-1500 words, one named author (Marcin Nowak), a "last reviewed" date, and a link to the matching service page. Topics are keyword hypotheses; validate with Search Console / a keyword tool before writing.

| Slug | Supports |
|---|---|
| `jakie-dokumenty-do-kredytu-hipotecznego` | hipoteczny |
| `zdolnosc-kredytowa-co-ja-tworzy` | hipoteczny |
| `kredyt-na-firme-jakie-dokumenty` | firmowy |
| `kredyt-dla-jednoosobowej-dzialalnosci-kiedy-bank-odmawia` | firmowy |
| `kredyt-gotowkowy-co-sprawdzic-przed-podpisaniem` | gotówkowy |
| `czy-warto-korzystac-z-doradcy-kredytowego` | all (trust, links to process page) |

Legal wording (loan cost, representative APR examples, "agent of ..." disclosure) needs client/lawyer sign-off before the money pages go live.

## 5. Navigation and conversion

- Header: Kredyt hipoteczny, Kredyt firmowy, Kredyt gotówkowy, O mnie, Poradnik, **Zadzwoń** (button, `tertiary`). Mobile: sticky bottom call bar, 48px target.
- Footer: NAP, hours, links to policies, `[CONFIRM: registration/disclosure line]`.
- Repeated CTA block: "Zadzwoń" + "Umów spotkanie" (address Czyżówka 16/205). No countdowns, no urgency.

## 6. Technical and local SEO checklist

- Static or SSG output, self-hosted Fraunces/Inter (per brand.md), images with Polish alt text, `width/height`, WebP/AVIF, `CREDITS.md` entries.
- One H1 per page, unique title (<=60 chars) and description (<=155) per page; pattern: `<Topic> Kraków | Marcin Nowak, ekspert finansowy`.
- `sitemap.xml`, `robots.txt` (allow AI crawlers unless client objects), canonical tags, `lang="pl"`, HTTPS, no hreflang needed.
- Create/claim Google Business Profile with identical NAP (verification is the biggest local ranking lever; ask client). Check Bing Places too.
- Schema: no `AggregateRating`/`Review` until real reviews exist; no `FAQPage` for SERP benefit (retired May 2026); no HowTo.
- Core Web Vitals target: LCP < 2.5 s, INP < 200 ms, CLS < 0.1.
- Name collision: always "Marcin Nowak, ekspert finansowy, Kraków" in titles, H1 and schema (`Person` with `jobTitle`).

## 7. Open questions for the client (block launch)

1. Which firm/network does he represent, if any, and what disclosure is required?
2. KNF/agent registration number and legal form.
3. Email address, existing website/social profiles.
4. Which banks/partners, and how he is paid (only state what he confirms).
5. Real reviews with permission to quote; years of experience; tone preference.
6. Which sub-products he handles (refinancing, construction loans, leasing, consolidation).

## 8. Phasing

1. **Launch (10 pages):** Home, 3 services, process, about, contact, 2 policies. Needs answers 1-3 only for the disclosure line.
2. **Weeks 2-6:** Poradnik hub + 6 articles; Google Business Profile live; Search Console + sitemap submitted.
3. **Later:** `/opinie/` once real reviews exist; expand guides from Search Console queries.

## 9. DEMO MODE: invented content (replaces every `[CONFIRM]` above)

All values below are fictional placeholders for a demo. Replace before any real launch.

**Facts**
- Experience: 12 lat w bankowości i doradztwie kredytowym; 9 lat jako niezależny ekspert.
- Affiliation: niezależny, współpracuje z ok. 20 bankami (m.in. PKO BP, mBank, ING, Pekao, Santander, Millennium).
- Registration: agent pośrednictwa kredytowego, nr rejestru KNF: DEMO-000000.
- Legal form: jednoosobowa działalność gospodarcza. NIP 000-000-00-00 (demo).
- Pay: usługa dla klienta bezpłatna, wynagrodzenie od banku (demo statement).
- Email: kontakt@nowak-finanse.example. Domain: nowak-finanse.example.
- Sub-products: kredyt na zakup, budowę i refinansowanie; kredyt dla JDG i spółek, leasing; konsolidacja i kredyt gotówkowy.
- Numbers: 1 200+ rozmów z klientami, 480 uruchomionych kredytów (demo).

**Reviews (demo only, label "przykładowe opinie" in the HTML comments, not on page)**
- "Pan Marcin wytłumaczył wszystko krok po kroku, bez nacisku." , Anna K., Kraków
- "Kredyt firmowy dostaliśmy po odmowie w naszym banku." , Tomasz W., Kraków
- "Konsolidacja zajęła dwa spotkania, wszystkie papiery przygotowane." , Ewa M., Wieliczka
- Rating widget: 4,9 / 5 z 64 opinii (demo). `/opinie/` is allowed in the demo.

**Process page (3 steps)**: 1. Rozmowa telefoniczna (15 min) 2. Spotkanie na Czyżówce, przegląd dokumentów 3. Porównanie ofert i wniosek, wsparcie do podpisania umowy.

**Example copy (PL)**
- H1 home: "Marcin Nowak, ekspert finansowy w Krakowie. Kredyt wytłumaczony prostymi słowami."
- Sub: "Hipoteki, kredyty dla firm i gotówkowe. Porównam oferty z ok. 20 banków i poprowadzę Pana/Panią do podpisu."
- CTA: "Zadzwoń: 691 661 190" / "Umów spotkanie, Czyżówka 16/205"
- Meta title: "Doradca kredytowy Kraków | Marcin Nowak, ekspert finansowy"

**Demo exceptions to the brand anti-goals**: invented credentials, ratings and reviews are allowed for the demo only. Still no real bank logos, no real rates/RRSO, and no real KNF number. Real-person collision rule stays: always "ekspert finansowy, Kraków".

**Schema in demo**: `AggregateRating` (4.9 / 64) and `Review` allowed on the demo only; remove before production.
