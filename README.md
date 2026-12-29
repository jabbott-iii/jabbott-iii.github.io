# jabbott.dev

Engineering log, resume and deployment hub for Joseph Abbott III, served by GitHub Pages at
<https://jabbott.dev>. Every layout, style and script is hand-written; no theme is used.

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | Landing page: greeting, Resume / Log / Deployments / Market tiles, Projects and Archive columns |
| `log.html` | `/log/`, the engineering log: featured-post carousel, project filters, search, newest-first post grid |
| `_layouts/post.html` | Individual post page (same look as the log) |
| `resume.html` | `/resume/`, built from `_data/resume.yml` |
| `deployments.html` | `/deployments/`, every site deployed from a repository |
| `market.html` | `/market/`, every app released to the public on an app store, built from `_data/releases.yml` |
| `_includes/seo.html` | Title, description, canonical, Open Graph, Twitter and JSON-LD for every page |
| `_data/projects.yml` | Projects listed on the home page and referred to by posts and `llms.txt` |
| `_data/deployments.yml` | Deployed sites listed in the Deployments menu and page |
| `_data/releases.yml` | Production releases listed on the Market page and counted on its home page tile |
| `assets/css/style.css`, `assets/js/site.js` | All styling and behavior |
| `robots.txt`, `sitemap.xml`, `feed.xml`, `llms.txt`, `llms-full.txt` | Crawler, feed reader, and answer-engine files, generated from the data above |

## Writing a post

Add `_posts/YYYY-MM-DD-slug.md`:

```yaml
---
title: "Munus v4.0 Release"
date: 2026-11-02 09:00:00 -0700
categories: [intro]        # keeps URLs in the existing /intro/YYYY/MM/DD/ shape
project: munus             # a slug from _data/projects.yml; drives the filter chips and sidebar
kind: Release              # Release, Update, Demo, Contribution, Policy, Maintenance…
description: "One or two sentences. Used for the card, search results and AI summaries."
image: https://…           # optional; otherwise the first image in the post, else a generated plate
---
```

The layout is applied automatically. A leading `# Heading` in the post is shown as the post's
sub-headline, so the page keeps a single `<h1>`.

## Removing a post

Deleting a post breaks every link to its address. To keep those links working, add the old
address to `redirect_from` in the front matter of the post that replaces it:

```yaml
redirect_from:
  - /intro/2026/08/24/Munus-v2.html
```

The jekyll-redirect-from plugin then writes a page at the old address that forwards to the new
post. Copy the old address from the live <https://jabbott.dev/sitemap.xml> rather than building it
from the file name: GitHub Pages builds in UTC, so a post dated in the evening in a US time zone
can get the next day's date in its address.

## Projects and the archive

The home page lists every project in `_data/projects.yml` with its summary, status, and links to the
repository and its log entries. A project whose repository also has an entry in
`_data/deployments.yml` gets a **Website** link to that site, on its card, in the sidebar of its
posts, in `llms.txt`, and in the structured data. To archive a project, set `status: Archived`: it
moves from the Projects column to the Archive column, and `llms.txt` lists it under
"Archived projects".

In each column, the project with the most GitHub stars comes first. `assets/js/site.js` asks the
GitHub API for the star counts, at most once an hour in each browser tab, and sorts the cards. Cards
with the same number of stars keep the order of the file. So do all cards when JavaScript is off or
GitHub can't be reached. The log's filters, `llms.txt`, and the structured data always use the order
of the file, so keep the file in star order too.

To point archived projects at a post about them, list their slugs in that post's front matter, as
`archived_projects: [munus, cryptare]`. Each listed project's card gets an **Archive log** button
that opens the newest such post, and its line in `llms.txt` links to that post. The Munus,
Cryptare, Salus, and Capsus cards point at the December 1, 2026 archive post this way.

To take a project off the site's project lists without breaking the pages that refer to it, set
`listed: false`. It leaves the Projects and Archive columns, the project list in `llms.txt`, and
the home page's structured data. Its posts, its **Log** filter, the resume, and the Market page
still find it by its slug. Denarii Dolor is set up this way: it appears on the Market page as a
released app instead of as a project.

Links from before the log moved to `/log/` (`/?project=…` and `/?q=…`) are forwarded to `/log/`.

## Deployments button

The header's **Deployments** menu lists `_data/deployments.yml`. When it opens it also asks the
GitHub API for any of your non-fork repositories with Pages switched on and adds the ones missing
from the file, so a new deployment shows up before the file is updated. Add an entry to the file
to give a deployment a proper description, structured data and (for sites under `jabbott.dev`) a
sitemap entry. If the site publishes its own `llms.txt` or `sitemap.xml`, add their addresses as
`llms` and `sitemap`: `llms.txt` links to the first, and `robots.txt` lists the second. Leave out
`sitemap` for a site on another host, such as `lunite-lang.org`: that host's own `robots.txt` has to
list it.

## Market

The fourth home page tile opens `/market/`, which lists every app released to the public on an app
store. To add a release, add an entry to `_data/releases.yml`:

```yaml
- name: Denarii Dolor
  project: denarii-dolor   # a slug from _data/projects.yml; supplies the language and log link
  platform: Android
  store: Google Play
  store_url: https://play.google.com/store/apps/details?id=com.denariidolor
  price: US$0.99           # the store's US price, as US$ and the amount or as Free
  category: FinanceApplication   # schema.org applicationCategory
  privacy: /denarii-dolor/privacy-policy/   # optional
  summary: "One or two sentences about what the app does."
```

The entry gets a card on `/market/`, a line in `llms.txt`, and structured data, and the tile's count
goes up by one.

## Resume

`_data/resume.yml` holds the resume, copied word for word from the signed-in view of the LinkedIn
profile. When LinkedIn changes, update the matching entries and the `synced` date. Leave out the
"Bachelor of Science, Software Engineering" entry under LinkedIn's licenses and certifications:
the degree is already under education, and LinkedIn lists it there only to host its verification
link. The `clearance` field and the matching skill appear on the public page, and `llms.txt` lists
the field; delete both from the file if the clearance should not be public. LinkedIn's About section
was empty at the last sync, so the page has none. If it comes back, add `about` and `top_skills`
lists to the file.

## SEO and GEO

Every page gets a title, description, canonical URL on `jabbott.dev`, Open Graph and Twitter
cards, and one JSON-LD graph: `WebSite` and `Person` everywhere, plus `WebPage` with the project
list (home), `Blog` (`/log/`),
`BlogPosting` + `BreadcrumbList` (posts), `ProfilePage` (resume) and `CollectionPage` (deployments).
For generative engines, `robots.txt` explicitly allows the major AI crawlers, `llms.txt` gives a
plain-text summary with links to every page, project and deployment, and `llms-full.txt` carries
the full text of every post.

`feed.xml` is an Atom feed of every post with its full text, linked from every page's `<head>`.
Feed readers subscribe to it, and search engines read it as a list of recent posts, which is why
`robots.txt` lists it as a sitemap next to `sitemap.xml`.

### Search engine verification

Google Search Console and Bing Webmaster Tools both need proof that you own the site before they
accept a sitemap. A DNS TXT record added in Cloudflare verifies the whole domain, including
`www` and every project site, and needs no change here. To verify with a meta tag instead, paste
the tag's `content` value into `webmaster_verifications` in `_config.yml` (`google` or `bing`);
every page then carries the tag. Bing can also import a site that Search Console has verified.
Submit `https://jabbott.dev/sitemap.xml`, plus the project sitemaps that `robots.txt` lists.

### Project sites and subdomains

Project sites GitHub Pages serves under this domain (`https://jabbott.dev/<Repo>/`) share this
site's `robots.txt` and `sitemap.xml`, so listing them in `_data/deployments.yml` is enough for
crawlers to find them. If the project site builds its own `sitemap.xml`, as Doctrina's does, set
its entry's `sitemap` so `robots.txt` lists it: crawlers read `robots.txt` only at the root of the
host, so they would never find a sitemap inside `/Doctrina/` on their own. List a project site's
other pages that readers may look for on their own,
such as Nadir's instructions, under its entry's `pages`: each gets a sitemap entry and a link in
`llms.txt`. Each project site's own pages still need their own head tags. Paste this
into the project site's `<head>` and fill in the placeholders:

```html
<link rel="canonical" href="https://jabbott.dev/Nadir/">
<meta name="description" content="One-sentence summary of the project.">
<meta name="author" content="Joseph Abbott III">
<link rel="author" href="https://jabbott.dev/resume/">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Joseph Abbott III">
<meta property="og:title" content="Nadir">
<meta property="og:description" content="One-sentence summary of the project.">
<meta property="og:url" content="https://jabbott.dev/Nadir/">
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Nadir",
  "url": "https://jabbott.dev/Nadir/",
  "description": "One-sentence summary of the project.",
  "isBasedOn": "https://github.com/jabbott-iii/Nadir",
  "isPartOf": { "@id": "https://jabbott.dev/#website" },
  "author": { "@id": "https://jabbott.dev/#person" }
}
</script>
```

A deployment on its own subdomain (for example `nadir.jabbott.dev`) or its own domain (for example
`lunite-lang.org`) is a separate host, so it also needs its own `robots.txt` (copy this repo's and
change the `Sitemap:` line), its own `sitemap.xml`, and ideally its own `llms.txt` that links back to
<https://jabbott.dev/llms.txt>.

### Cloudflare

`jabbott.dev` is proxied through Cloudflare. If the site gets stuck in a redirect loop, the usual
cause is the SSL/TLS mode being **Flexible** (Cloudflare asks GitHub over HTTP, GitHub redirects to
HTTPS, repeat); set it to **Full** and let GitHub Pages issue its certificate. Cloudflare's
"Block AI bots" / managed `robots.txt` settings override this repo's `robots.txt`, so leave them
off if answer engines should be able to cite the site.

## Running locally

```bash
bundle install
bundle exec jekyll serve
```
