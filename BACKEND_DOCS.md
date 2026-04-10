# SlingLearn Backend Documentation

## Overview

SlingLearn is an AI-powered learning platform that generates personalized AI learning plans based on user survey responses. Users complete a quiz, pay €3.99 via Stripe, and receive a customized email report.

---

## Page Structure

### User Flow

```
index.html → quiz.html → payment.html → success.html → Email delivered
   (Landing)    (Survey)    (Checkout)     (Confirmation)
```

### Pages

| Page | Purpose | Key Features |
|------|---------|--------------|
| `index.html` | Landing page | Hero section, CTA to quiz, social meta tags |
| `quiz.html` | 12-question survey | Progress bar, dynamic questions, stores answers |
| `payment.html` | Stripe checkout | €3.99 one-time payment, product preview |
| `success.html` | Post-payment | Email capture, triggers email send, confetti animation |
| `complete.html` | Legacy email capture | (Pre-payment flow, still available) |
| `admin.html` | Admin dashboard | View submissions, password protected |

---

## Survey Flow

### Quiz Structure (12 Questions - v3.0)

The survey collects:
- Role (e.g., Marketing Manager, Developer, Executive)
- Industry (Technology, Finance, Healthcare, etc.)
- AI confidence level (Beginner → Expert)
- AI interests (Content, Automation, Data, etc.)
- Use cases (Drafting, Analysis, Research, etc.)
- Main challenges (Time, Tools, Prompts, Strategy)

### Technical Implementation

```javascript
// Quiz data stored in localStorage
const answers = {
  role: "...",
  industry: "...",
  confidence_level: "...",
  ai_interests: [...],
  use_cases: [...],
  challenges: [...]
};

// Passed to payment page via URL params or sessionStorage
sessionStorage.setItem('quizAnswers', JSON.stringify(answers));
```

### Question Types
- Single select (radio buttons)
- Multi-select (checkboxes)
- Slider (confidence level)

---

## Email Flow

### Provider: Resend
- **Free tier:** 3,000 emails/month
- **Domain verified:** slingai.ai (can send from @slingai.ai)
- **From address:** `SlingLearn <hello@slingai.ai>`

### API Endpoint: `/api/send-email.js`

**Request:**
```javascript
POST /api/send-email
Content-Type: application/json

{
  "email": "user@example.com",
  "role": "Marketing Manager",
  "industry": "Technology",
  "confidence_level": "Intermediate",
  "ai_interests": ["Content", "Automation"],
  "use_cases": ["Drafting", "Research"],
  "challenges": ["Time", "Prompts"]
}
```

**Response:**
```javascript
{
  "success": true,
  "id": "email_id_from_resend"
}
```

### Email Template Content

The personalized email includes:
1. **Welcome section** - Reassurance that user isn't behind
2. **Profile snapshot** - Role, industry, AI level
3. **LLM comparison** - ChatGPT, Claude, Gemini with use cases
4. **Visual & creative tools** - Video, audio, image AI tools
5. **"How to not sound like AI"** - 5 patterns to avoid
6. **APIs for non-technical people** - Explainer section
7. **2-week learning roadmap** - Day-by-day action items
8. **Mindset shift** - Motivation and CTA

### Dynamic Content

Email personalization based on:
- **Experience level** → Beginner vs advanced tips
- **Industry** → Hot trends for their sector
- **Main challenge** → Targeted recommendations

```javascript
function getHotTrends(industry) {
  const trends = {
    'Technology / Software': ['AI coding assistants', 'LLM APIs & agents', 'AI-powered DevOps'],
    'Marketing / Creative': ['AI content generation', 'Video AI tools', 'Personalization at scale'],
    'Finance / Banking': ['AI risk modeling', 'Document processing', 'Fraud detection'],
    // ...
  };
  return trends[industry] || ['AI productivity tools', 'Workflow automation', 'Prompt engineering'];
}
```

---

## Payment Flow

### Provider: Stripe
- **Price:** €3.99 (one-time)
- **Mode:** Payment (not subscription)
- **Currency:** EUR

### API Endpoint: `/api/create-checkout.js`

**Request:**
```javascript
POST /api/create-checkout
Content-Type: application/json

{
  "answers": { /* quiz data */ }
}
```

**Response:**
```javascript
{
  "sessionId": "cs_test_..."  // Stripe Checkout Session ID
}
```

### Stripe Checkout Configuration

```javascript
{
  payment_method_types: ['card'],
  line_items: [{
    price_data: {
      currency: 'eur',
      product_data: {
        name: 'AI Learning Plan',
        description: 'Your personalized AI learning roadmap'
      },
      unit_amount: 399  // €3.99 in cents
    },
    quantity: 1
  }],
  mode: 'payment',
  success_url: 'https://slingai.ai/success.html?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://slingai.ai/payment.html',
  metadata: {
    answers: JSON.stringify(answers)  // Store quiz data with payment
  }
}
```

### Frontend Integration

```javascript
// payment.html
const stripe = Stripe('pk_live_...');

async function handlePayment() {
  // Create checkout session
  const response = await fetch('/api/create-checkout', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ answers: quizAnswers })
  });
  
  const { sessionId } = await response.json();
  
  // Redirect to Stripe Checkout
  await stripe.redirectToCheckout({ sessionId });
}
```

---

## Infrastructure

### Hosting: Vercel
- **Framework:** Static site + serverless functions
- **Functions directory:** `/api/`
- **Auto-deploy:** Connected to Git repo

### Database: Supabase
- **Project:** slinglearn
- **URL:** `https://qwoochkadliraxuayhbt.supabase.co`
- **Table:** `submissions` (stores all form data)

### Analytics: Google Analytics
- **Tracking ID:** G-GC6K58BHB4
- **Pages tracked:** All pages

---

## Brand Style

### Colors

| Color | Hex | Usage |
|-------|-----|-------|
| Purple | `#A855F7` | Primary gradient start |
| Pink | `#EC4899` | Primary gradient middle |
| Orange | `#F97316` | Primary gradient end |
| Background | `#0a0a0f` | Dark mode base |
| Text | `#ffffff` | Primary text |
| Muted text | `rgba(255,255,255,0.7)` | Secondary text |

### Typography

| Font | Usage | Weights |
|------|-------|---------|
| **Sora** | Headlines, logo, CTAs | 400, 600, 700, 800 |
| **DM Sans** | Body text, UI elements | 400, 500, 700 |

```html
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700;800&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
```

### Gradient

Primary gradient used throughout:
```css
background: linear-gradient(270deg, #A855F7, #EC4899, #F97316);
```

### Design Elements
- **Border radius:** 16px (cards), 12px (buttons), 100px (badges)
- **Shadows:** Subtle purple glow on hover
- **Animations:** Pulse dots, floating nodes, scale transitions
- **Background:** Grid pattern + gradient blobs

---

## API Keys & Secrets

### Environment Variables (Set in Vercel)

```bash
# Resend
RESEND_API_KEY=re_ibf1S967_Gy6PjxDnMwBCEAcynHZFSDx1

# Stripe
STRIPE_SECRET_KEY=sk_live_...
STRIPE_PUBLISHABLE_KEY=pk_live_...

# Supabase
SUPABASE_URL=https://qwoochkadliraxuayhbt.supabase.co
SUPABASE_ANON_KEY=...
```

### API Keys (Hardcoded - Consider moving to env)

| Service | Key | Status |
|---------|-----|--------|
| Resend | `re_ibf1S967_...` | Active |
| Stripe (Live) | `sk_live_51TGkmS...` | Active |
| Google Analytics | `G-GC6K58BHB4` | Active |

---

## File Structure

```
slinglearn/
├── index.html           # Landing page
├── quiz.html            # 12-question survey
├── payment.html         # Stripe checkout page
├── success.html         # Post-payment confirmation
├── complete.html        # Legacy email capture
├── admin.html           # Admin dashboard
├── sample-report.html   # Email preview
├── sample-report.md     # Email content source
├── logo.png             # Brand logo
├── og-image.jpg         # Open Graph image
├── preview-image.png    # Social preview
├── logos/               # Partner logos
│   └── [25 logo files]
├── api/
│   ├── send-email.js    # Email sending function
│   └── create-checkout.js # Stripe checkout function
├── .vercel/             # Vercel config
└── SlingLearn-Sample-Report.pdf  # Sample output
```

---

## Security Notes

### Admin Dashboard
- **URL:** `/admin.html`
- **Password:** `slinglearn2026`
- **Recommendation:** Move to proper auth

### CORS
All API endpoints allow `*` origin:
```javascript
res.setHeader('Access-Control-Allow-Origin', '*');
```

### Recommendations
1. Move API keys to Vercel environment variables
2. Add rate limiting to `/api/send-email`
3. Implement proper admin auth (Supabase Auth)
4. Add CSRF protection for payment flow

---

## Future Improvements

### Planned Features
- [ ] Email sequences (drip campaign)
- [ ] Email open/click tracking
- [ ] A/B test quiz questions
- [ ] Team analytics dashboard
- [ ] Slack/Discord integration

### Known Issues
- Vercel login expires periodically (run `vercel login`)
- Quiz answers stored in sessionStorage (cleared on browser close)

---

## Contact

- **Website:** https://slingai.ai
- **Email:** hello@slingai.ai
- **Telegram Group:** SlingLearn (-1003897781404)

---

*Last updated: April 2026*
