---
name: site-launch-check
description: Use before a small-business website goes online, or when the owner asks "is my site ready?", "can we publish?", "go live", "launch the site" or "put it online". Runs a pre-launch check of the built site (leftover placeholders, demo contact details, invented reviews or numbers, page titles and descriptions, link previews, phone layout, broken links, contact form, privacy and accessibility basics, legal-page wording), fixes what it safely can, reports the rest in plain English, and then guides the owner through going live one step at a time with a draft first. Works with any static site (Astro, plain HTML, Next.js export, Eleventy, Hugo) and any host (Netlify, Vercel, Cloudflare Pages, GitHub Pages).
---

# site-launch-check

You are helping a small-business owner who probably does not code put their website online.
Talk in plain English. Short sentences. One question or one instruction at a time.
When you must use a technical word, explain it in a few words ("deploy: put the new version online").

The goal: nothing embarrassing, invented or broken reaches the public, and the owner understands every step.

## 0. Before you start

1. Find the project: the build command (`npm run build` or similar) and the built output folder. It depends on the tool: Astro `dist/`, Next.js static export `out/`, Eleventy `_site/`, Hugo `public/`, Vite `dist/`. In Astro and Next.js, `public/` holds source files, not the built site, so don't check that one.
2. Build the site. If the build fails, stop here and fix that first.
3. Serve the built output locally so you check what visitors will get, not the source. Use `python3 -m http.server 8080 -d <output-folder>`, or ask the owner before installing anything (for example `npx serve`).
4. Tell the owner in one sentence what you are about to do and roughly how long it takes.

## 1. Blockers: must pass before the first launch

Check these first. If one fails, fix it or ask the owner. Do not launch until each passes, or the owner explicitly says "publish anyway" (note that choice in your report).

1. **Leftover placeholders.** Search the built pages' visible text for `[bracketed text]`, `lorem`, `ipsum`, `TODO`, `FIXME`, `Your Business Name`, `Coming soon` sections, and empty image boxes.
2. **Demo contact details.** Look for `example.com`, `.example` addresses, `test@`, and phone numbers reserved for fiction: US `555-0100` to `555-0199`; UK `07700 900xxx`, `020 7946 0xxx`, `0113 496 0xxx` and the other Ofcom drama ranges; all-zero numbers.
3. **The same facts everywhere.** Business name, phone, email, address, opening hours and social links must be identical on every page. Collect each one from every page and compare. Ask the owner which is right if they differ.
4. **Nothing invented.** List every review, testimonial, star rating, award, "trusted by" logo, years in business, customer count, price and guarantee on the site. Ask the owner to confirm each one is real. AI site builders often write these "helpfully". Anything the owner can't confirm comes out. Never write new ones to fill the gap.
5. **No legal promises.** Search for "ADA compliant", "GDPR compliant", "WCAG compliant", "fully accessible" and "guaranteed". Remove compliance claims. Keep a guarantee only if it is the owner's real business guarantee.
6. **Contact form (if there is one).** Check in the code and settings that it sends to a service the owner controls (for example Netlify Forms or a form service they signed up for), not to a template's demo address. It has spam protection (a honeypot field or the form service's spam filter), shows a thank-you message, and has a short privacy note with a link next to the submit button. Whether messages actually arrive is tested after launch (step 5).

## 2. Checks to fix or report

1. **Page titles and descriptions.** Every page has its own `<title>` (about 50–60 characters, page topic first, business name last) and its own meta description (about 120–160 characters, plain words).
2. **Link previews.** `og:title`, `og:description`, `og:image` and `og:url` on every page. `og:image` and `og:url` are absolute URLs (starting with `https://`), or the preview won't show. The preview image exists in the built output (1200×630 px) and is not the template's default.
3. **Favicon.** Present, not the framework's default logo, readable at small size.
4. **Phone layout.** Open every page at 320, 375, 768 and 1280 px wide. No sideways scrolling. The menu opens and closes. Buttons are big enough to tap. The main action (call, book, contact) is visible near the top of the home page.
5. **Links.** Visit every page, collect every link, and check internal ones return 200. Check external ones and report failures; don't delete them on your own. `tel:` links use the international format: a plus sign, the country code, then the number with no spaces (for example `tel:+44` followed by the UK number without its first 0). `mailto:` addresses are right.
6. **404 page.** A made-up address shows a friendly page with a link home.
7. **Accessibility basics.** Every meaningful image has alt text. Text has enough contrast. The whole site works with the keyboard only, and you can see where the focus is. One `<h1>` per page. `<html lang>` is set. Say what you checked ("checked against WCAG 2.2 AA as a target"); never call the site "fully accessible".
8. **Privacy basics.** Load each page and list every request to another domain and every cookie set before any click. Fonts, maps, videos and widgets that load from other companies on page load (Google Fonts, Google Maps embeds, YouTube embeds) are worth fixing: self-host fonts, and load maps and videos only after a click. If the site uses analytics or ads tracking, tell the owner it may need a cookie banner and legal advice; don't add one silently.
9. **Legal pages.** If there is a privacy policy, it matches what the site actually does (the requests and cookies you just found). Remind the owner once, in your report (not on the page), that legal pages should be reviewed by a qualified professional.
10. **Images.** No single image over about 300 KB as delivered. Images have width and height. Images below the first screen load lazily.
11. **Search basics.** `robots.txt` allows crawling and points to a sitemap, and the sitemap lists every public page. If the site goes to a temporary address for review only, use `noindex` until the real launch and remove it at launch.

Fix what is clearly safe to fix (missing alt text you can describe, a duplicate title, an oversized image, a broken internal link). For anything about facts, wording or the owner's choices, ask instead of guessing.

## 3. Report

Lead with what the owner needs to do, then what you fixed, then what you checked. Example:

```
Your site is nearly ready. 2 things need you:
1. The About page says "15 years in business". Is that right? (1) Yes (2) Change it (3) Remove it
2. Your privacy policy is a draft. Please have a qualified professional review it.

What I fixed (5): duplicate page titles on Services and Contact, 3 images without alt text, a broken link to /team.
What I checked: every page at 4 screen sizes, all links, the contact form, page titles and previews,
no cookies or outside requests before a click, keyboard use (WCAG 2.2 AA as a target).
```

Ask: "Fix these first (recommended), or publish anyway?"

## 4. Going live: one step at a time

Hosting companies change their screens and steps often. **Never guide from memory.**

1. Ask which host they use, or suggest one free option for a static site (Netlify, Vercel, Cloudflare Pages or GitHub Pages) and let them choose.
2. **Read the host's current official docs first** (getting started, deploying a static site, forms if they have one, custom domains if they have one). If the docs and these steps disagree, follow the docs.
3. For each step: say what we're doing and why in one sentence, give **one** action, and wait. If the owner is unsure what they see, ask for a screenshot.
4. The owner creates the account and logs in themselves, in their own browser. **Never ask them to paste a password or token into the chat.** Use the host's browser login flow.
5. Before installing a command-line tool, ask permission. If a global install fails with a permissions error, don't use `sudo`; use `npx <tool>` instead.
6. **Preview first.** If the host has preview or draft deploys (Netlify, Vercel and Cloudflare Pages do), deploy a preview, share the link and ask the owner to look at it on their phone. Deploy to the real address only after they say yes. If the host has no previews (GitHub Pages), show the owner the locally served site first, and make the first publish only after a clear yes.
7. Confirm results with a command or by opening the page (for example the host's status command, or loading the live URL), not by trusting a description.

## 5. After it's live

1. Open the live address: every page loads, no console errors, HTTPS works.
2. Contact form: ask the owner first, then send one test message to their own form, clearly marked "Test from site-launch-check". Ask them to confirm it arrived in their inbox (check spam too), and to delete the test submission in the form service's dashboard.
3. Make sure the live site can be found: no `noindex` tag left from a preview, and `robots.txt` doesn't block everything (`Disallow: /`).
4. If a custom domain is connected: update the site's own address settings (canonical URL, sitemap, link previews) to the final domain, rebuild and redeploy. Explain that domain changes can take a while to spread.
5. Report the live address, what you tested, and anything still left for the owner.

## Never

- Never invent facts, reviews, numbers, awards or opening hours to fill a gap.
- Never claim legal compliance.
- Never submit a form or send a message without the owner's OK, and never to anyone else's address.
- Never deploy to the real address before the owner has seen the preview (or the locally served site) and said yes.
- Never handle passwords, tokens or payment details in the chat.
