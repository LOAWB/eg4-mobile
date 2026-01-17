# EG4 Solar Mini-Split Landing Page - Build Spec

## Project Overview

Build a high-converting landing page funnel for the EG4 12K BTU Hybrid Solar Mini-Split. The page features a scroll-controlled exploded view animation and captures leads via GoHighLevel webhook.

**Target Audience:** Homeowners interested in solar-powered cooling, off-grid living, energy savings

**Conversion Goal:** Lead capture for free estimate consultation

---

## Current State

The project folder contains:
- `index.html` - Working landing page with scroll animation
- `frames/` - 160 JPG animation frames (f001.jpg - f160.jpg)
- `README.md` - Deployment notes

**What works:**
- Canvas-based scroll animation (mobile-friendly)
- Basic stats section with number tickers
- Features grid
- Testimonial marquee
- Basic CTA and form

**What needs improvement:**
- Form needs validation and proper UX
- Missing trust signals and social proof
- No sticky header
- No FAQ section
- No urgency elements
- Footer is basic

---

## GHL Webhook Integration

**URL:**
```
https://services.leadconnectorhq.com/hooks/8uDfZwEms36rykE5axKL/webhook-trigger/33001a8d-ed27-46ea-990c-5d26635640f8
```

**Payload:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+14805551234",
  "zipCode": "85001",
  "projectType": "new-install",
  "source": "EG4 Landing Page",
  "submittedAt": "2025-01-16T12:00:00.000Z"
}
```

---

## Design System

```css
/* Colors */
--bg-primary: #000000;
--bg-secondary: #0a0a0f;
--bg-card: rgba(255,255,255,0.02);
--border-subtle: rgba(255,255,255,0.06);
--text-primary: #ffffff;
--text-secondary: rgba(255,255,255,0.6);
--text-muted: rgba(255,255,255,0.4);
--accent-primary: #e94560;
--accent-secondary: #00d9ff;

/* Font */
font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;

/* Radius */
buttons/inputs: 8px
cards: 12-16px
badges: 100px
```

---

## Sections to Build

### 1. Sticky Header

Appears after scrolling past hero.

```
[EG4]                         [📞 (480) 555-0123]  [Get Quote]
```

- Transparent at top, solid #000 on scroll
- Phone is tel: link
- Button scrolls to #quote
- Mobile: hide phone text, show icon only

---

### 2. Enhanced Hero Overlay

Add to existing hero section:

- Subheadline below title: "Cut cooling costs 80%. No inverter required."
- CTA button: "Get Free Quote →" scrolls to #quote
- Trust row: "✓ 10-Year Warranty • ✓ ENERGY STAR® • ✓ Free Shipping"

---

### 3. Problem/Solution Section

After stats section. Two columns, stack on mobile.

**The Problem:**
- ❌ Traditional AC drains your wallet
- ❌ Inverter losses waste 15-20% of solar
- ❌ Grid dependency leaves you vulnerable
- ❌ Complex installations cost thousands

**The EG4 Solution:**
- ✓ Direct 48V DC = zero conversion loss
- ✓ Runs on solar alone during peak hours
- ✓ Seamless grid backup when needed
- ✓ DIY-friendly installation

---

### 4. How It Works Section

After features. Three steps horizontal (vertical on mobile).

```
[1] 📋              [2] 📞              [3] ✅
Request Quote       We Call You         Get Installed

Fill out form       Solar specialist    Professional setup
below - 30 sec      calls within 24hr   or DIY with support
```

---

### 5. Enhanced Form Section

Section ID: `#quote`

**Header:**
- Eyebrow: "FREE ESTIMATE"
- Headline: "Get Your Custom Solar Cooling Quote"
- Subheadline: "Join 2,500+ homeowners saving with EG4"

**Form Fields:**
```
[First Name*]     [Last Name*]
[Email Address*]
[Phone Number*]                  (type="tel")
[ZIP Code*]                      (5 digits)
[Project Type*]                  (dropdown)
  - What describes your project? (placeholder)
  - New Installation
  - Replacing Existing AC
  - Off-Grid / Solar Setup
  - Commercial Project
  - Not Sure Yet

[Get My Free Quote →]
```

**Validation:**
- All fields required
- Email: valid format
- Phone: 10 digits
- ZIP: 5 digits
- Inline error messages
- Red border on invalid (#e94560)
- Checkmark on valid

**Submit Flow:**
1. Validate all fields
2. Button → "Sending..."
3. POST to webhook
4. Success → show thank you
5. Error → show message, re-enable

**Thank You State (replaces form):**
```
✓ Quote Request Received!

Thanks [firstName]! A solar cooling specialist
will call you within 24 hours.

Check your email for confirmation.

[Request Another Quote]
```

**Below Form:**
- 🔒 Your information is secure and never shared
- 📞 Prefer to talk? Call (480) 555-0123

---

### 6. Trust & Social Proof

**Above testimonial marquee:**
- "Trusted by 2,500+ Homeowners"
- ★★★★★ 4.9/5 (127 reviews)

**Below testimonial marquee - badge row:**
```
[ENERGY STAR®]  [10-Year Warranty]  [Made in USA]  [BBB A+]
```

Style as pill badges with subtle borders.

---

### 7. FAQ Accordion

After testimonials, before final CTA.

**Header:**
- Eyebrow: "QUESTIONS"
- Headline: "Frequently Asked Questions"

**Questions:**

▶ How much can I really save on cooling costs?
> Most customers see 60-80% reduction. Direct DC eliminates inverter losses, and running during peak sun means minimal grid usage.

▶ Does it work when there's no sun?
> Yes! Hybrid system automatically switches to grid when solar is insufficient. You're never without cooling.

▶ How hard is installation?
> Many customers self-install with our video guides. Professional installation also available.

▶ What's included in the warranty?
> 10-year comprehensive warranty covering compressor, parts, and labor.

▶ What solar panels do I need?
> Works with any 48V DC array. Our team recommends the right setup during consultation.

**Behavior:**
- Click to expand/collapse
- Smooth animation
- Arrow rotates when open

---

### 8. Final CTA with Urgency

After FAQ.

```
LIMITED TIME OFFER

$500 Off Professional Installation
When You Request a Quote This Month

[Get My Free Quote →]

Offer expires [last day of current month]
*Or choose DIY and keep the savings
```

- Dynamic date with JS
- Button scrolls to #quote
- Background glow effect

---

### 9. Enhanced Footer

```
────────────────────────────────────────────────
EG4 Electronics

Products        Support         Company
Mini-Split      Installation    About
Batteries       Warranty        Contact
Inverters       FAQ             Careers

📍 Phoenix, AZ  |  📞 (480) 555-0123  |  ✉️ sales@eg4electronics.com

© 2025 EG4 Electronics. All rights reserved.
Privacy Policy  |  Terms of Service
────────────────────────────────────────────────
```

Three columns, stack on mobile.

---

## Technical Notes

1. **Keep everything in index.html** - inline `<style>` and `<script>`

2. **Preserve animation code** - don't modify the canvas/frame loading

3. **Smooth scroll for anchors:**
```javascript
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', function(e) {
    e.preventDefault();
    document.querySelector(this.getAttribute('href')).scrollIntoView({
      behavior: 'smooth'
    });
  });
});
```

4. **Phone links:** Display `(480) 555-0123`, href `tel:+14805550123`

5. **Form won't work locally** - CORS blocks webhook, test after deploy

---

## Acceptance Criteria

- [ ] First animation frame visible on load (no scroll needed)
- [ ] Scroll animation smooth on mobile + desktop
- [ ] Sticky header appears on scroll
- [ ] Form validates all fields with inline errors
- [ ] Form posts to GHL webhook
- [ ] Thank you message shows with user's name
- [ ] FAQ accordion works
- [ ] All phone numbers are tel: links
- [ ] Mobile layout is touch-friendly
- [ ] No console errors
- [ ] No horizontal scroll on mobile

---

## Deployment

Static site on Render:
- Build Command: (blank)
- Publish Directory: `.`

Kevin handles domain and marketing.
