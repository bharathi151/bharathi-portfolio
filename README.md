# Bharathi Diyyala — Portfolio

[![Live](https://img.shields.io/badge/Live-Netlify-00C7B7?style=flat-square)](https://bharathi-diyyala.netlify.app)
[![GitHub](https://img.shields.io/badge/GitHub-bharathirazorpay-181717?style=flat-square&logo=github)](https://github.com/bharathirazorpay)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/bharathi-diyyala-4447691b3)

> **AI Operations Center Portfolio** — Product Dev Engineer II @ Razorpay

## Features

- Real-time particle network hero canvas
- Animated skill bars with scroll-triggered reveal
- Full work experience timeline (Razorpay, EasyEcom, FieldProxy, iB Hubs)
- WhatsApp instant contact button (opens WhatsApp directly)
- Contact form with real-time WhatsApp + Email notifications
- Visit tracking — get WhatsApp/Email alert on every page view
- CRT scanline aesthetic with custom cursor

## Tech Stack

Single-file portfolio (`index.html`) — no build step required.

- HTML5 / CSS3 (custom variables, animations, grid)
- Vanilla JavaScript (ES5 compatible)
- [CallMeBot API](https://www.callmebot.com/) — WhatsApp notifications
- [EmailJS](https://www.emailjs.com/) — Email notifications

## Local Development

```bash
# Clone the repo
git clone https://github.com/bharathirazorpay/portfolio.git
cd portfolio

# Open directly in browser
open index.html

# Or serve locally
npx serve .
# OR
python3 -m http.server 3000
```

## Deploy to Netlify (Recommended)

### Option 1 — Drag & Drop (30 seconds)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `portfolio` folder onto the page
3. Get a live URL instantly

### Option 2 — GitHub + Netlify (auto-deploys)
1. Push this repo to GitHub
2. Log in to [netlify.com](https://netlify.com)
3. Click **"Add new site" → "Import from Git"**
4. Select your GitHub repo
5. Build command: *(leave empty)*
6. Publish directory: `/` (root)
7. Click **Deploy**

Every `git push` auto-deploys.

### Option 3 — GitHub Pages
1. Push to GitHub
2. Go to repo **Settings → Pages**
3. Source: `main` branch, `/ (root)`
4. Save — live at `https://bharathirazorpay.github.io/portfolio`

## Setting Up Notifications

### WhatsApp (Free via CallMeBot)
1. Save **+34 644 52 74 90** in WhatsApp contacts
2. Send: `I allow callmebot to send me messages`
3. You receive your API key via WhatsApp
4. Open the live site → scroll to **Notification Panel**
5. Enter your phone number + API key → click **Save & Test**

### Email (Free via EmailJS)
1. Sign up at [emailjs.com](https://emailjs.com)
2. Connect your Gmail/Outlook under **Email Services**
3. Create an **Email Template** with these variables:
   - `{{message}}` — notification body
   - `{{time}}` — timestamp
   - `{{page_url}}` — page URL
4. Copy **Public Key**, **Service ID**, **Template ID**
5. Enter in the Notification Panel on your live site

Once configured, you'll receive alerts for:
- Every portfolio visit
- Every contact form submission

## Customization

Edit `index.html` directly:

| What to change | Where |
|---|---|
| Your name & title | Search `Bharathi` and `Diyyala` |
| Hero stats bar numbers | `.hs-n` values in hero section |
| Work experience | `#experience` section |
| Projects | `#projects` section |
| Contact info | `#contact` section |
| Skill percentages | `data-w` attributes (0.0–1.0) |

## Contact

- **Email**: bharathi151273@gmail.com
- **WhatsApp**: [+91 9959681503](https://wa.me/919959681503)
- **LinkedIn**: [bharathi-diyyala-4447691b3](https://www.linkedin.com/in/bharathi-diyyala-4447691b3)
- **GitHub**: [bharathirazorpay](https://github.com/bharathirazorpay)

---

## Built With Claude AI

This portfolio was entirely designed and generated using **[Claude](https://claude.ai)** by Anthropic.

> "Designed and coded in a single conversation with Claude AI."

[![Built with Claude](https://img.shields.io/badge/Built%20with-Claude%20AI-00D4FF?style=flat-square&logo=anthropic)](https://claude.ai)

See [CLAUDE.md](./CLAUDE.md) for full attribution details.
