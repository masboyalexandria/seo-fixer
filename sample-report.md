# SEO Fixer report — examples/flawed-dental-page.html

**Score: 36/100** · 3 pass · 6 warn · 6 fail · target keyword: "dental implants"

## What was found

- Title (4 chars): "Home"
- Meta description (0 chars): missing
- Headings: 10 total, 2 H1
- Images: 4 (3 missing alt)
- Internal links: 5 of 5 total
- Body words: 611
- Structured data: none
- FAQ pairs detected: 3

## Checks

- [PASS] **Title tag present** — "Home"
- [FAIL] **Title length 30–60 chars** — 4 characters. Titles over ~60 chars get truncated in results; under 30 usually waste the strongest relevance signal on the page.
- [FAIL] **Target keyword in title** — Keyword "dental implants" missing from the title.
- [FAIL] **Meta description present** — No meta description — the snippet will be scraped from page text and rarely reads like an ad.
- [FAIL] **Exactly one H1** — 2 H1s found ("Brightpath Dental Studio", "Our Services") — the page's main topic signal is split.
- [WARN] **Target keyword in H1** — Keyword "dental implants" missing from the H1.
- [WARN] **Heading hierarchy has no level skips** — Skips: H1 → H3 at "General Dentistry". Skipped levels confuse the document outline search engines build.
- [FAIL] **Images have alt text** — 1/4 images carry an alt attribute (3 missing entirely). Alt text is how image search and screen readers read the page.
- [WARN] **Canonical URL set** — No canonical link — duplicate URL variants (tracking params, trailing slashes) can split ranking signals.
- [FAIL] **Open Graph tags complete** — Missing: og:title, og:description, og:image, og:type. Without these, shared links render with scraped text and often no image — fewer clicks from every share.
- [WARN] **Structured data present** — No JSON-LD found — the page can't qualify for rich results (FAQ, article cards) it may already deserve.
- [PASS] **Content depth (≥600 words)** — 611 words of body text. Thin pages rarely hold rankings for competitive terms; short landing pages are the exception, not the rule.
- [PASS] **Internal links present** — 5 internal link(s). Internal links distribute authority and tell search engines which pages matter.
- [WARN] **Anchor text is descriptive** — 2 generic anchor(s): "click here", "read more". Anchor text is a relevance signal for the target page; "click here" says nothing.
- [WARN] **Keyword in opening paragraph** — Keyword "dental implants" not in the opening paragraph — early topical clarity helps both ranking and reader trust.

## Fixes, highest impact first

### 1. Replace the title tag

*Why it matters:* The title is the strongest on-page relevance signal and the headline of your search result — it moves both ranking and click-through rate.

```html
<!-- option 1 (42 chars) -->
<title>Dental Implants | Brightpath Dental Studio</title>
<!-- option 2 (42 chars) -->
<title>Brightpath Dental Studio — Dental Implants</title>
<!-- option 3 (39 chars) -->
<title>Dental Implants: Why Patients Choose Us</title>
```

### 2. Replace the meta description

*Why it matters:* The meta description is your ad copy in the results page — it doesn't rank the page, but it decides whether the ranking earns a click.

```html
<!-- option 1 (136 chars) -->
<meta name="description" content="We are a dental studio located in the heart of the city, and we have been helping families smile with confidence for over fifteen years.">
<!-- option 2 (153 chars) -->
<meta name="description" content="Dental Implants: We are a dental studio located in the heart of the city, and we have been helping families smile with confidence for over fifteen years.">
<!-- option 3 (157 chars) -->
<meta name="description" content="Our team of dentists and hygienists offers gentle, modern dental care for patients of all ages, from routine checkups and cleanings to implants, orthodontics">
```

### 3. Fix the heading outline

*Why it matters:* One H1 states the page's topic; a skip-free outline is the table of contents search engines and screen readers navigate by.

```html
<!-- corrected outline -->
<!--
H1 Brightpath Dental Studio
  H2 Our Services
    H3 General Dentistry
    H3 Implants and Crowns
  H2 Why Patients Choose Us
  H2 Frequently Asked Questions
    H3 Do you accept dental insurance?
    H3 How much does a dental implant cost?
    H3 Are you open on weekends?
  H2 Book Your Visit
-->
<h1>Brightpath Dental Studio</h1>
<h2>Our Services</h2>
<h3>General Dentistry</h3>
<h3>Implants and Crowns</h3>
<h2>Why Patients Choose Us</h2>
<h2>Frequently Asked Questions</h2>
<h3>Do you accept dental insurance?</h3>
<h3>How much does a dental implant cost?</h3>
<h3>Are you open on weekends?</h3>
<h2>Book Your Visit</h2>
```

### 4. Add FAQPage structured data

*Why it matters:* Valid JSON-LD is the entry ticket to rich results; FAQ schema can expand your result with the page's own Q&As, Article schema clarifies authorship and topic.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Do you accept dental insurance?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, we work with all major dental insurance providers and we file the claim for you at the front desk. Before treatment begins, we check your coverage and tell you exactly what your share of the cost will be, so you can decide with full information. If you do not have insurance, ask about our in-house membership plan, which covers two checkups and cleanings a year plus a discount on other treatment."
      }
    },
    {
      "@type": "Question",
      "name": "How much does a dental implant cost?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A single dental implant with crown typically costs between $2,400 and $3,800 at our studio, depending on whether bone grafting is needed. Your first consultation includes the 3D scan and a written estimate, and we offer interest-free payment plans over twelve months. The estimate we give you is the price you pay — if the plan changes mid-treatment, we discuss it with you before any additional work is done."
      }
    },
    {
      "@type": "Question",
      "name": "Are you open on weekends?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "We are open on Saturday mornings from 8 a.m. to 1 p.m. for checkups, cleanings, and emergency appointments. Sunday appointments are reserved for genuine emergencies through our on-call line. If you are in pain on a weekend, call the studio number and the answering service will reach the dentist on duty within the hour."
      }
    }
  ]
}
</script>
```

### 5. Add alt text to 3 image(s)

*Why it matters:* Alt text feeds image search and accessibility; descriptive alt (not keyword stuffing) is a ranking input and a legal/accessibility baseline.

```html
<img src="/images/logo.png" alt="Brightpath Dental Studio logo">
<img src="/images/dental-chair-treatment-room.jpg" alt="Dental Chair Treatment Room — Brightpath Dental Studio">
<img src="/images/IMG_2041.jpg" alt="[Describe this image (appears under &quot;General Dentistry&quot;): subject, action, setting — one plain sentence]">
```

### 6. Add Open Graph / Twitter tags

*Why it matters:* OG tags control how the page looks when shared; a titled card with an image earns measurably more clicks than a scraped bare link.

```html
<meta property="og:title" content="Dental Implants | Brightpath Dental Studio">
<meta property="og:description" content="We are a dental studio located in the heart of the city, and we have been helping families smile with confidence for over fifteen years.">
<meta property="og:type" content="website">
<meta property="og:image" content="/images/dental-chair-treatment-room.jpg">
<meta name="twitter:card" content="summary_large_image">
<!-- og:image must be an absolute URL in production — prefix your domain -->
```

### 7. Replace generic anchor text

*Why it matters:* Descriptive anchors tell search engines (and readers) what the target page covers; "click here" wastes that signal.

```html
<!-- /implants: change "click here" to words describing the destination, e.g. the target page's H1 -->
<!-- /visit: change "read more" to words describing the destination, e.g. the target page's H1 -->
```

## Honest limits

- On-page only: this audit covers what the page itself controls. It does not build backlinks, track rankings, or measure keyword volume.
- Rankings also depend on site authority, competition, and content quality. These fixes remove self-inflicted handicaps; they do not guarantee positions.
- Schema above is generated strictly from real page content — no invented ratings, reviews, or dates. Keep it that way when you paste it in.
