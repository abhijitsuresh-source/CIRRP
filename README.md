# CIRRP: Citizen-Led Infrastructure Repair & Reimbursement Policy

An interactive explainer site for the CIRRP policy proposal by Abhijit Suresh, published alongside The Banyan Shades. It is a proposal only. No city has adopted it and no reimbursement is available.

The design comes from a Google Stitch export. The site is plain static HTML with no build step and no backend.

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | Home & Sizer: hero, plain-language intro ("What is CIRRP?"), pothole sizer, eligibility checker, five steps, evidence, safeguards, and policy as a product |
| `policy-explainer.html` | Same content without the sizer, with a "Policy at a glance" card |
| `read-respond.html` | Page-by-page guide to the PDF, video essay block, feedback form, about the proposal |
| `CIRRP_Policy_v2.pdf` | The 33-page v2 policy (Google Drive export) |

Each HTML file is self-contained. Tailwind CSS was compiled ahead of time (v3.4.17) and inlined, so there is no Tailwind CDN dependency. Fonts (Bitter, Plus Jakarta Sans, Red Hat Mono) and Material Symbols icons load from Google at runtime.

## Deploy on Vercel

1. Put this folder in a Git repo, or keep it as it is.
2. Import it in Vercel, or run `vercel` inside the folder.
3. Framework preset: **Other**. Build command: empty. Output directory: empty (or `.`).

Any static host works the same way (Netlify, GitHub Pages, Cloudflare Pages).

## Run locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Things to configure

- **Feedback email:** the form on `read-respond.html` builds a `mailto:` link to `abhijitsuresh99@gmail.com`. There is no server. To change the address, search for it in `read-respond.html`.
- **Video essay:** the button reads "Video coming soon". When the video is published, replace it with a link to the YouTube URL.
- **YouTube channel:** the footer shows "The Banyan Shades" as plain text. Add a link once you have the channel URL.
- **PDF:** if you replace `CIRRP_Policy_v2.pdf` with a new export, check the "33 pages" text and the six page ranges on `read-respond.html` (pp. 1-5, 6-11, 12-18, 19-20, 21-24, 25-33).

## Sizer logic

The sizer on the home page uses these rules, taken from the policy:

- Volume in litres = pi / 4 x length x width x depth (in cm) / 1000
- Cold mix: Rs 280 per 25 kg bag, about 9 to 10 litres per bag
- Bags needed = volume / 10 (low) to volume / 9 (high), rounded up
- Minor pothole: under 1 m2 and under 15 cm deep
- Materials cap Rs 1,500, plus up to Rs 500 if a local worker is hired (Rs 2,000 in all)
- Larger holes need prior city approval

These are planning figures. Local prices will differ and the real reimbursement is the documented cost within the caps.

## Policy changes in v2

- Hot mix replaced by readymade cold mix per IRC:116-2014, and torch or open flame advice removed
- Statistics corrected: about 25% of central infrastructure projects behind schedule (MoSPI via PIB), 9.9% of investment wasted (PMI Pulse of the Profession 2018)
- Phone number removed from the public document
- Fraud safeguards added: deliberate-damage clause, 48-hour verification window for repeat claimants and estimates above Rs 1,500, claim limits, repeat-location flag

## Known limits

- The "active" item in the contents sidebar is static (no scroll tracking).
- The feedback form depends on the visitor having a mail app.
- Fonts and icons could not be tested offline; check them once on the live URL.

## Credits

Policy and site content: Abhijit Suresh. Design: Google Stitch export. Published with The Banyan Shades, a YouTube channel on Indian history, the constitution and politics.
