## Voice

**Evidence status: INFERRED, not evidenced.** research.md `## Tone signals` is NONE (no site, socials or review replies found) and `## Review sentiment` is NONE. Everything below is derived from the trade (Polish mortgage / business-loan / cash-loan advisor, Kraków, solo "ekspert finansowy") and the audience. All of it is an assumption until the client states a tone preference.

- **Formal vs casual: warm-professional, leaning formal.** Polish "Pan/Pani" address, no slang. Basis: the trade is regulated and money-sensitive (research.md Raw notes, compliance points). Only weak signal: the brief's colloquial "firmówki"/"gotówki" (research.md Tone signals) suggests the person is practical and plain-spoken, so copy stays plain and avoids bank jargon. Assumption.
- **Premium vs budget: neither. Credible, unflashy, mid-market.** Basis: no pricing or positioning found (research.md Unverified). Avoid luxury cues and also "fast cash" discount cues. Assumption.
- **Traditional vs modern: modern-clean with a human tone.** Basis: the closest comparable, a solo expert with a personal-brand site (research.md Competitors, Tomasz Wostal), is praised for patience and clear explanations. That is secondhand and about a competitor, not the client. Assumption.
- **Copy rules (Polish):** short sentences, concrete next step (call, meeting at Czyżówka 16/205), explain in plain words. No pressure or urgency language. No claims that are not in research.md `## Verified facts` or `## Client-confirmed`. Unverified items render as `[CONFIRM: ...]`.

## Design tokens

```yaml
---
version: alpha
name: Nowak Finanse Warm
description: Warm, calm, trust-first system for a solo Kraków finance advisor.
colors:
  primary: "#1F3A4D"
  secondary: "#4F6B5E"
  tertiary: "#A8482F"
  neutral: "#FAF6F0"
  surface: "#FFFFFF"
  surface-alt: "#F1E9DD"
  on-surface: "#1E252B"
  on-surface-muted: "#55606A"
  on-primary: "#FFFFFF"
  on-tertiary: "#FFFFFF"
  border: "#DDD2C2"
  error: "#B3261E"
typography:
  headline-display: { fontFamily: "Fraunces, Georgia, serif", fontSize: 52px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.01em }
  headline-lg: { fontFamily: "Fraunces, Georgia, serif", fontSize: 38px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.01em }
  headline-md: { fontFamily: "Fraunces, Georgia, serif", fontSize: 26px, fontWeight: 600, lineHeight: 1.25 }
  body-lg: { fontFamily: "Inter, system-ui, sans-serif", fontSize: 19px, fontWeight: 400, lineHeight: 1.65 }
  body-md: { fontFamily: "Inter, system-ui, sans-serif", fontSize: 16px, fontWeight: 400, lineHeight: 1.65 }
  body-sm: { fontFamily: "Inter, system-ui, sans-serif", fontSize: 14px, fontWeight: 400, lineHeight: 1.55 }
  label-lg: { fontFamily: "Inter, system-ui, sans-serif", fontSize: 16px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 0.01em }
  label-sm: { fontFamily: "Inter, system-ui, sans-serif", fontSize: 13px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 0.06em }
rounded:
  sm: 8px
  md: 16px
  lg: 24px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 64px
  section: 96px
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: 16px
    height: 52px
  button-primary-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: 16px
    height: 52px
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: 16px
    height: 52px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 32px
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px
    height: 52px
---
```

Notes for the builder:
- Page background `neutral`; alternate sections with `surface-alt`. Headline colour `primary`; body `on-surface`; secondary text `on-surface-muted` (about 5.9:1 on neutral).
- `tertiary` is the single call-to-action colour (call button, meeting request). `secondary` only for small accents (icons, dividers).
- Fraunces and Inter both cover Polish diacritics (ą ć ę ł ń ó ś ź ż). Self-host in `public/`, no CDN hotlink.
- Layout: max content width 1120px, 12-column grid desktop, single column below 768px, section padding `spacing.section` desktop / 64px mobile. Phone number as tappable `tel:` link, min 48px touch target.
- Elevation: soft, low shadow only (`0 8px 24px rgba(31,58,77,0.08)`), plus 1px `border` lines.
- **Imagery:** warm natural daylight, real Kraków context (Old Town / Kazimierz street details, Czyżówka neighbourhood, tidy desk with documents and coffee, hands signing or pointing at paper), shallow depth of field, muted warm grading. No posed handshake stock, no smiling-couple-with-keys, no money piles, no cityscapes at night. If a portrait of Marcin Nowak is not supplied by the client, do not fake one; use object and place imagery instead. Every image needs a CREDITS.md entry.

## Style skill choice

**soft**

Reasoning: this is a solo local advisor in Kraków whose offer (mortgages, business loans, cash loans) is a high-anxiety money decision. The main conversion barrier is trust, which fits the guide "soft = local/family/trust-first". Minimalist would read as corporate or premium-editorial, and the research shows no evidence of premium positioning. Brutalist is wrong for a consumer finance trade. A soft warm system is also already in the repo (commit acfd920, home page built on it), so this choice keeps the build consistent. The choice rests on the trade and audience, not on client-specific evidence, since none was found.

## Anti-goals

- **No invented credentials, ratings, or rate promises.** No fake "5.0 / 200 opinii" badge, no star ratings, no testimonials, no "licensed / KNF-registered / agent of NOTUS" claims, no awards, years of experience or client counts. Competitor Credit Space shows a Trustindex 5.0 (research.md Competitors); do not imitate that without real, client-supplied reviews. KNF number, firm affiliation and experience are `[CONFIRM: ...]` until the client provides them (research.md Unverified).
- **No numbers on cost.** No "od 0%", "najniższa rata", "RRSO od X%", "gwarancja kredytu", "100% skuteczności", "bez BIK", or example installments, unless the client supplies them with compliant wording (research.md Raw notes, compliance).
- **No NOTUS Finanse, ANG or other network look-alike.** Czyżówka 16 matches a NOTUS office, but affiliation is unverified. Do not use their logos, colours or "oddział" phrasing, and do not imply he represents any bank or network.
- **No name-collision confusion.** Other Marcin Nowaks exist (a Linklaters lawyer, an IPOPEMA analyst, a lawyer in Włocławek; research.md Sources). Always pair the name with "ekspert finansowy" and Kraków. Do not borrow anyone's bio or photo.
- **No generic bank/fintech clichés.** No navy-and-gold "bank" gradients, padlock or shield icons as decoration, house-in-hand icons, piggy banks, rising arrows, or handshake stock photos.
- **No pressure patterns.** No countdown timers, "ostatnie miejsca", or "szybka gotówka od ręki" urgency, and no payday-loan styling (neon green, giant percent signs).
- **No cold or flashy styling.** No dark mode hero, glassmorphism, heavy animation, or brutalist and tech-startup looks, which clash with the chosen soft style.
- **No invented content.** No lorem ipsum, no placeholder images, no made-up opening hours, email, website or social links; phone and address come only from the brief and stay flagged until confirmed.
