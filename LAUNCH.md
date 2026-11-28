# Al-Maun Website — Launch Readiness Checklist

*Prepared for the Al-Maun Neighborly Needs board. Tracks what is live on almaunlv.org and what is still open.*

---

## Where things stand

The new site is live at https://www.almaunlv.org, served by GitHub Pages from the `main` branch of this repo (no build step; a push to `main` publishes). It has 16 pages, Al-Maun's real photos, logo and favicon, and an automated smoke-test suite in `test/`.

**Pages:** Home · Our Story · Programs · NutriPass (Nutrition Passport) · Impact · Events & Prayer · Get Involved · Give · Contact · **Survey** · Youth Conference · In Memoriam · 404 · Privacy · Terms · Donor Policy.

**Forms do not have a backend yet.** Every form (contact, volunteer, RSVP, workshop, survey, feedback) tells the visitor that nothing is sent from the site, then opens a pre-filled email to almaun@gmail.com in their own email app, with a copy-the-text option. Messages arrive only if the visitor sends that email. `site.js` can post to Web3Forms instead, but only after someone creates a Web3Forms account and pastes its access key (step 1 below).

**There is no analytics.** The site loads no tracking scripts.

---

## ✅ Done
- [x] Full responsive design, all pages, light/dark themes, accessible base (focus states, alt text, reduced-motion)
- [x] Real Al-Maun logo + designed brand mark & favicon; **crisp vector wordmark** available
- [x] Dropdown nav, working modals (program details, RSVP, volunteer, contact, workshop signup), image lightbox
- [x] **Real program photos** (replaced the AI-generated ones with authentic Al-Maun photos)
- [x] **Survey page** built (email-capture "coming soon", matching their live page) + linked in footer
- [x] Forms hand off to a pre-filled email (see above)
- [x] SEO meta/OG/Twitter/canonical on every page; `sitemap.xml`; `robots.txt` allows indexing
- [x] **Automated smoke-test suite** (`test/`): load errors, mobile+desktop overflow, broken links, SEO basics, mobile menu, modals
- [x] Fact-checked vs the old site. ZIP is **89106** (the old site's "89121" was a typo)
- [x] **Donations** stay on Squarespace; Give buttons point at `https://donate.almaunlv.org/donate-almaun` (subdomain connected and set as the Squarespace site's primary domain, www prefix off, 16 Oct 2026). Old pages on the Squarespace site disabled; the donate page is its homepage.
- [x] Hosting on GitHub Pages with the `www.almaunlv.org` custom domain (`CNAME`); old Squarespace addresses reach the new pages through small redirect pages (`home.html`, `cart.html`, `level-1.html` …)

## Still open
- [ ] **Web3Forms key** so forms send directly (step 1). Until then the email hand-off stays.
- [ ] Search Console: submit `https://www.almaunlv.org/sitemap.xml`
- [ ] *(Optional, later)* Lightweight CMS (Decap/Sveltia) so staff self-edit events/text
- [ ] *(Optional, later)* Switch to fee-free donations, a separate step

## Steps

| # | Step | Who | ~Time |
|---|------|-----|-------|
| 1 | **web3forms.com**: create an account with almaun@gmail.com, copy the access key, paste it into `assets/site.js` `WEB3FORMS_KEY`, push to `main`, then send one test from each form and confirm it arrives | Al-Maun + us | 15 min |
| 2 | **Verify after any change:** `BASE=https://www.almaunlv.org node test/smoke.mjs` (run `npm install` in `test/` once), plus a phone spot-check | Us | 10 min |

## 📄 Final real content from Al-Maun
- [ ] High-resolution **photo originals** + more variety
- [ ] Real current **prayer times** + **office hours** (Jumu'ah 1:00 PM confirmed)
- [ ] **Leadership/staff bios + photos** (Sister Nisaa tribute page already built)
- [ ] **Verified donation impact figures** ($25 = …, etc. are illustrative)
- [ ] Real **event dates** + **Youth Conference** details
- [ ] Legal counsel review of Privacy / Terms / Donor Policy

## ⚖️ Old URL → new page (redirect map; on GitHub Pages these are redirect stub pages)
| Old (Squarespace) | New |
|---|---|
| `/home` | `/` |
| `/about` | `/about.html` |
| `/contact` | `/contact.html` |
| `/donate-almaun` | `/give.html` |
| `/nutritionpassport` | `/nutrition-passport.html` |
| `/level-1`, `/level-2`, `/level-3`, `/nutrition-passport-bonus` | `/nutrition-passport.html` (+ `#level-1` … `#bonus`) |
| `/resources-workshops` | `/programs.html` |
| `/youthconference` | `/youth-conference.html` |
| `/survey` | `/survey.html` |
| `/cart` | `/give.html` |

## 🧹 Known follow-up
- **Home-page CSS consolidation:** `index.html` carries its own inline copy of the base styles instead of linking `assets/bp.css`. It renders correctly, but shared-component changes must be mirrored into it by hand. The smoke suite now catches any resulting drift. Consolidating it is a clean post-launch task (deferred to avoid changing the approved home page mid-review).

