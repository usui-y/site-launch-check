# site-launch-check

**A free Claude Code skill that checks a small-business website before it goes online, then walks you through going live one step at a time.**

Made your site with AI? It probably looks fine. This skill looks for the things that don't show at first glance: leftover placeholders, demo phone numbers, reviews nobody wrote, missing page titles, a menu that breaks on a phone, a contact form with no spam protection.

## Why I made this

I build websites for small businesses in Japan. More and more of my clients now arrive with sites they made with AI.

They often look finished. Then I look closer, and the same things are missing every time:

- Placeholder text like `[Your phone number]` still on the page
- Reviews and "15 years in business" that the owner never wrote. The AI added them to be helpful.
- No page titles or descriptions for Google
- A layout that scrolls sideways on a phone
- A contact form that sends nowhere, or sends spam straight to the owner

AI usually won't check what you didn't ask for. And if you don't know the words, you can't ask. So I wrote down the checks I run before every launch.

## What it checks

**Before launch (these must pass)**
- Leftover placeholders and `lorem ipsum`
- Demo contact details (`example.com`, fictional `555-01xx` numbers)
- Business name, phone and hours the same on every page
- Every review, rating, award and number confirmed by you
- No "ADA compliant" or "fully accessible" promises
- The contact form goes to a service you control, with spam protection

**Fixed, or reported to you**
- Page titles and descriptions
- Link previews and favicon
- Phone layout at 4 screen sizes
- Broken links and the 404 page
- Alt text, contrast, keyboard use
- Outside requests and cookies before a click
- Image sizes, sitemap, robots.txt

Then it helps you go live: it reads your host's **current** docs (Netlify, Vercel, Cloudflare Pages or GitHub Pages), gives you one step at a time, and shows you a **preview first**. The real address only changes after you've looked at it and said yes.

## What it looks like

**You:** Is my site ready to go online?

**Claude (with site-launch-check):**
> Your site is nearly ready. 2 things need you:
> 1. The About page says "15 years in business". Is that right? (1) Yes (2) Change it (3) Remove it
> 2. Your privacy policy is a draft. Please have a qualified professional review it.
>
> What I fixed (5): duplicate page titles on Services and Contact, 3 images without alt text, a broken link to /team.
>
> What I checked: every page at 4 screen sizes, all links, the contact form, page titles and previews, no cookies or outside requests before a click, keyboard use (WCAG 2.2 AA as a target).
>
> Fix these first (recommended), or publish anyway?

## Install

One command, with the [skills](https://skills.sh) installer:

```bash
npx skills add usui-y/site-launch-check
```

Or copy the folder by hand:

```bash
# for all your projects
mkdir -p ~/.claude/skills
cp -r skills/site-launch-check ~/.claude/skills/

# or for one project only
mkdir -p .claude/skills
cp -r skills/site-launch-check .claude/skills/
```

Restart Claude Code. Then ask "Is my site ready to go online?" or "Help me launch the site."

## Questions

### Does it work with my site builder?

It works with any site that builds to plain files: Astro, plain HTML, Eleventy, Hugo, or a static export from Next.js. It does not work inside hosted builders like Wix or Squarespace, because Claude Code can't see their files.

### Will it put my site online by itself?

No. You create the hosting account and log in yourself. Claude shows you a preview first (or the site running on your computer, if your host has no previews) and waits for your OK before the real address changes. It never asks for your password, and it asks before sending even a test message through your form.

### Why does it ask me about my reviews and numbers?

Because AI site builders often write believable reviews, ratings and "years in business" to fill empty space. Publishing them means quoting customers who don't exist. The skill lists every one and asks you to confirm it, change it or remove it.

### Does it make my site legally compliant?

No, and it will never say so. It checks accessibility against WCAG 2.2 AA as a target and looks at privacy basics. Legal pages should be reviewed by a qualified professional.

### Is it free?

Yes. MIT license. Use it, change it, share it.

## Want the whole site built, not just checked?

This skill is the last step of a bigger kit I made. **[Autopilot Site Kit](https://nyacoai.gumroad.com/l/autopilot-site-kit)** turns Claude Code into a careful web designer for your small business. It reads a short questionnaire about your business (or interviews you), plans the pages around the one thing you want visitors to do, shows you designs that professionals are using now for your kind of business, builds every page, runs six inspectors, and then does this launch check for you.

## Other free things

- **[draft-first](https://github.com/usui-y/draft-first)**: Claude drafts emails, posts and forms, shows you the text, and waits for your OK.
- **[Your first AI agent: Claude Code](https://nyacoai.gumroad.com/l/first-ai-agent)**: a free guide for non-developers.

## License

MIT. Use it, change it, share it.
