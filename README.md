# 5 Free Checks for Your AI-Built Website

Built your site with an AI builder and can't find it on Google or in AI answers? These five checks take about 10 minutes and need only a browser. No sign-up, no tools to install.

This is the same checklist published at https://wildthistlemoon.com/ai-site-checks - kept in sync with that page. Easiest on a computer. In Chrome on Android you can type `view-source:` in front of a web address; Safari on iPhone has no page source view.

## 1. Can crawlers read your text?

- Open your homepage. Right-click and choose **View Page Source** (or press Ctrl+U on Windows, Cmd+Option+U on a Mac).
- Press Ctrl+F (Cmd+F on a Mac) and search for a few words from your main headline.

**Found it:** your text is in the page itself, which every crawler can read. **Not found:** your site builds its text with JavaScript after the page loads. Google can run JavaScript, though often later. Most AI crawlers don't, so they may receive a near-empty page. The fix is pre-rendering or server rendering; ask your builder for it by name.

## 2. Does robots.txt let crawlers in?

- Visit `yourdomain.com/robots.txt`.
- Look for `Disallow: /` under `User-agent: *`. That line asks every well-behaved crawler to stay off your whole site.
- Look for lines naming AI crawlers followed by `Disallow: /`. For ChatGPT, the one that matters is `OAI-SearchBot`: it decides whether ChatGPT search can show your site. `GPTBot` is OpenAI's training crawler and does not control that. Others to look for: `ClaudeBot` and `PerplexityBot`.
- Blocking training crawlers is a valid choice. Make sure each block is yours, not a default.

**No file at all** (a "not found" page) means crawlers treat everything as allowed. That is fine, but robots.txt is also where you tell crawlers where your sitemap is.

**robots.txt only asks.** A firewall, bot protection or CDN setting can still turn AI crawlers away when robots.txt lets them in. If your host or CDN has bot protection, check that it lets `OAI-SearchBot`, `ClaudeBot` and `PerplexityBot` through.

## 3. Is there a sitemap listing your real pages?

- Visit `yourdomain.com/sitemap.xml`, or the address on the `Sitemap:` line in your robots.txt.
- Check that it lists every page you want found, on your real domain. Watch for preview addresses and for pages you meant to hide.

**No sitemap, or the wrong addresses:** search engines can still find pages through links, but more slowly and less completely. Once it is right, submit it in Google Search Console.

## 4. Does every page have its own title and description?

- Open the page source (check 1) of three different pages: say your homepage, a service page and your contact page.
- On each, search for `<title` and for `name="description"`.

**The same title on every page** tells search engines and AI engines your pages are interchangeable. It is common on single-page apps, which send one file for every address. Each page needs a title and description that say what that page is about.

## 5. Did a "noindex" get left behind?

- In the page source of each key page, search for `noindex`. In a robots meta tag, it asks search engines to leave that page out of results. Builders sometimes set it on preview sites, and it can carry over to the live one.
- Then search Google for `site:yourdomain.com`. Pages that show up are in Google's index. Missing pages either aren't indexed yet or are being kept out.

A noindex can also be sent as a server header, which page source doesn't show. Check 5 can miss that one.

## What these checks can't tell you

- **Every page:** you checked a handful by hand. Problems often sit on the pages nobody opens.
- **Security exposure:** keys in your code, open database tables and headers aren't visible this way.
- **What AI engines say:** whether they name you, a competitor, or nobody, when buyers ask about what you do.
- **Whether a fix held:** a builder can report a fix as done when it isn't.

That is what a WTM-Ops report covers: your whole site, every check, and fix prompts for your builder. $297, delivered within 7 days of your intake. Fix packages add the fixes, each re-checked on the live site.

https://wildthistlemoon.com/wtm-ops

---

Wild Thistle Moon LLC | Christine Simonson
christine@wildthistlemoon.com
