# AGENTS.md: How to work on the GFS website

This is the operating guide for anyone, person or AI agent, who edits the
Gallagher Financial Services website. If you have write access to this GitHub
repo, this file is everything you need. Read it fully before your first change.

> **This repo is public.** Never commit passwords, FTP details, API keys,
> client information, or anyone's email address. Logins live in the firm's
> password manager and in encrypted GitHub Secrets, never in files.

---

## 1. What this is

- The public site at **https://gallagherfinancialservices.com**, a small
  static site (5 pages, no database, no WordPress, no PHP).
- **This repo is the source of truth.** The live server is a copy of the
  `main` branch. Never edit files directly on the server (cPanel File Manager):
  the next deploy overwrites them.

## 2. How a change goes live (the publish loop)

There are two copies of the site, and each has its own trigger:

| Copy | Address | Updates when |
|---|---|---|
| **Staging** (preview) | https://gfs-george.github.io/gfs-website/ | Automatically, about 30-60 s after anything is pushed to `main` |
| **Live** (public) | https://gallagherfinancialservices.com | **Only** when an approver clicks **Run workflow** |

Steps:

1. **Start clean.** `git status` should show branch `main`, up to date, nothing
   modified. If you are on another branch or have leftover changes, stop and
   find out why before you continue (someone may have parked unfinished work).
   Then `git pull`.
2. **Make the edit** (see section 5 for common tasks).
3. **Commit** only the files you changed, by name (`git add team.html`, never
   `git add -A` or `git add .`), with a message that says what changed and why.
4. **Push** to `main`. Staging rebuilds automatically.
5. **Check staging** in a browser: the page you changed, plus the homepage.
   Look for a blank page, broken images, or layout problems on a narrow
   (phone-sized) window too.
6. **Ask the approver to publish.** They go to
   https://github.com/gfs-george/gfs-website/actions, choose **Deploy to
   GoDaddy**, then **Run workflow** (branch `main`). It takes under a minute.
7. **Check the live site** after the deploy finishes. Hard-refresh with
   Ctrl+Shift+R.

A push alone never changes the live site. Only the approver's click does.

**Compliance:** Website content is advertising. New or changed wording about
services, credentials, performance, or the firm needs the firm's compliance
approval **before** it is published. Typo fixes and photo swaps generally do
not, but when in doubt, ask.

**Undo:** If a live change is bad, revert the commit (`git revert <id>`), push,
check staging, and have the approver run the deploy again. Every past version
is in the history.

## 3. Map of the files

```
index.html          Homepage: 3D chess piece, animated stock line, client portal links, services teaser
services.html       "What We Offer": tab list of the 5 services with detail panels
team.html           Team cards. The TEAM list near the top holds every person.
contact.html        Address, phone, hours, parking, building map
404.html/.shtml     "Page not found" page (the .shtml copy overrides a GoDaddy default; keep both)
refresh.jsx         Shared pieces on every page: top bar, nav, footer, mobile tab bar
refresh.css         Main stylesheet
pages.css           Styles for team / contact / services pages
colors_and_type.css Brand colors and fonts
.htaccess           Server rules: HTTPS, clean URLs, redirects, security headers, 404
robots.txt, sitemap.xml   For search engines
assets/             Logos, photos, buttons, the 3D model, self-hosted Three.js (assets/vendor)
.github/workflows/deploy.yml   The "Deploy to GoDaddy" button
```

**No build step.** Pages are plain HTML. The JSX is turned into JavaScript in
the visitor's browser by Babel, and React and Babel load from unpkg.com (with
integrity hashes). Edit a file, push, and it is done.

## 4. Rules that must not be broken

### Content and compliance
- **Footer disclosures** (Osaic / FINRA / SIPC text and the third-party-link
  disclaimer) are compliance text. Do not change the wording without
  compliance review.
- **Services advertised:** Financial Planning, Taxation, Insurance,
  Retirement, Estate. Charitable and Business planning were removed on
  purpose. Do not add them back.
- **Client portals:** only **eQuipt** (`https://app.osaic.com/equipt`) and
  **OneView** (`https://oneview.v2020-sai.com/`). A tax portal link was removed
  because Osaic did not approve it. **Do not re-add it** without written
  Osaic approval. The portal list is the `PORTALS` array in `index.html`.
- **Style:** the site avoids em dashes (the long dash). Use commas, colons, or
  hyphens instead.

### Email addresses: none, anywhere
- **No email address may appear in any file.** Spam harvesters scrape public
  repos. Team emails are assembled in the browser: `team.html` stores only
  the part before the @ (`emailUser: 'mark'`) and adds the domain at runtime.
  Keep that pattern when you add a person.
- **Not in commit metadata either.** Commit with your GitHub "noreply" email
  address (GitHub Settings > Emails > "Keep my email addresses private"), not a
  real address. Check it with `git config user.email` before your first commit.
- Never add a generic address such as `team@...`. It does not exist.

### Code safety
- **Anything that can fail must not take down the whole page.** The pages are
  React apps. If code inside a component throws an error, React removes the
  entire page and visitors see a **blank white page**. This happened in
  Dec 2026: browsers without graphics acceleration could not start the 3D
  chess piece, and the homepage went blank. Wrap optional extras (3D, animation,
  third-party widgets) in `try/catch` and let the page carry on without them.
- **Cache busting:** when you edit `refresh.css`, `pages.css`,
  `colors_and_type.css`, or `refresh.jsx`, raise the `?v=N` number on its
  `<link>`/`<script>` tag **in every page that loads it** (`404.html`
  loads the stylesheets too). Otherwise visitors keep the old cached file.
- **Fonts:** headline titles use Playfair Display, body text uses DM Sans,
  labels and UI use Inter. Do not add another font family without a reason.
- **Nav:** three links (What We Offer, The Team, Contact Us). These appear in
  the top nav, the mobile tab bar, and the footer. Change all three together.

### Server (`.htaccess`) and hosting
- `.htaccess` owns HTTPS, www-to-non-www, clean URLs (`/team` serves
  `team.html`), old-URL redirects, security headers, and the 404 page. Read
  its comments before you change it, and test on the live site right after
  deploying. GitHub Pages (staging) ignores `.htaccess`, so staging cannot
  test it.
- **Do not turn on cPanel's "Force HTTPS Redirect."** `.htaccess` already
  does it, and running both causes a redirect loop.
- The deploy **mirrors** the repo: a file deleted here is deleted on the
  server. Files that must exist on the server must be in the repo.

## 5. Common tasks

**Change a team member's title, bio, or photo:** edit their entry in the
`TEAM` list in `team.html`. Photos go in `assets/team photos/`: square images,
under about 300 KB.

**Add a team member:** copy an existing entry in `TEAM` and change `name`,
`title`, `role`, `emailUser` (only the part before the @), and `photo`.
`bio` is optional.

**Remove a team member:** delete their entry from `TEAM`, and delete their
photo file too.

**Change homepage or service wording:** the hero text and portal cards are in
`index.html`. Service names and descriptions are in `services.html` (detail
page) and the services teaser in `refresh.jsx`. Keep both in step.

**Change the phone number, address, or hours:** search every file for the old
value. It appears in several places (`refresh.jsx` for the top bar and
footer, `index.html`, `contact.html`).

**Add a page:** copy `contact.html` as a starting point. Add it to the nav
(top nav, mobile tab bar, footer), to `sitemap.xml`, and include the Google
Analytics snippet from the other pages' `<head>`.

## 6. Known quirks (not bugs to fix in a hurry)

- **Staging shows two 404 errors and no 3D chess piece.** The 3D files use
  root paths (`/assets/vendor/...`), which work on the live site but not
  under staging's `/gfs-website/` folder. Check the 3D piece on the live site.
- Internal links use `page.html`. The server 301-redirects them to clean
  `/page` URLs. This is harmless.
- The browser console warns about "in-browser Babel transformer." That is
  expected with no build step.
- Possible future work: a build step (pre-compile JSX, self-host React)
  for speed and resilience; a privacy policy page (Google Analytics terms
  expect one).

## 7. DNS and email: DO NOT TOUCH

The domain's DNS is at GoDaddy. Company email runs through a **regulated
archiving and compliance pipeline**. Its DNS records (MX, SPF, DMARC, DKIM,
autodiscover) must never be added, edited, or deleted as part of website
work. A mistake here bounces company email and creates a compliance problem.

- The **only** record the website uses is the `A` record for `@`. `www`
  follows it.
- **Never** use GoDaddy's "Connect a Domain" button. It can rewrite the whole
  DNS zone.
- `markgallagher.com` and `gfscfp.com` forward to the main site. `gfscfp.com`
  may also carry company email records, so leave its DNS alone too.

## 8. Analytics

Google Analytics 4 (ID `G-6VNFFKK0CK`) is pasted into the `<head>` of every
page. Any new page needs the same snippet. Outbound clicks, such as portal
logins, are tracked automatically.

## 9. Who can do what

| Task | Who |
|---|---|
| Edit files, push to `main`, check staging | Anyone with write access to this repo |
| **Publish to the live site** (Run workflow) | The designated approver |
| Approve new or changed marketing wording | Firm compliance |
| GitHub settings, Secrets, collaborators | Repo admin |
| GoDaddy hosting, DNS, domain renewals, SSL | GoDaddy account holder (logins in the firm password manager) |
| Google Analytics settings | Analytics account admin |

## 10. Notes for AI agents

- Follow sections 2 and 4 exactly. Do not push to any branch other than
  `main`, and do not run the deploy workflow yourself. Publishing to live is
  a human decision.
- Before you commit, re-read your diff for email addresses, secrets, and
  client information.
- After you push, confirm staging serves your change, for example by fetching
  the page and searching for the new text. Then tell the user exactly what to
  check and where.
- Verify visual changes in a real browser. A page can return HTTP 200 and
  still render blank (see "Code safety").
- On Windows PowerShell, write multi-line commit messages as single-quoted
  here-strings (`@'` ... `'@`, with the closing `'@` at the start of a line),
  and avoid double quotes inside them.
