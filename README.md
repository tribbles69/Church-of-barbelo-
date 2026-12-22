# The Church of Barbelo — website

A small static site. No build step, no dependencies.

## Publish it on GitHub Pages

1. Create a new repository, e.g. `church-of-barbelo`.
2. Upload everything in this folder to the root of the repo .
3. Go to **Settings → Pages**.
4. Under *Build and deployment*, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
5. Wait a minute or two. The site appears at `https://<your-username>.github.io/church-of-barbelo/`.

### Using your own domain

Add a file called `CNAME` at the root containing just your domain, e.g.:

```
churchofbarbelo.org
```

Then point a CNAME DNS record at `<your-username>.github.io`, and tick *Enforce HTTPS* in Settings → Pages.

## Posting a notice

Edit `news.json` directly on github.com (pencil icon → commit). Newest entries can go anywhere in the list — the page sorts by date itself. Each entry looks like:

```json
{
  "date": "2026-09-01",
  "tag": "Doctrine",
  "title": "Title of the notice",
  "body": "One or two sentences.",
  "link": "https://optional-link.example/"
}
```

`date` must be `YYYY-MM-DD`. `tag` and `link` can be left as empty strings.

## Before you go live

- **The domain and email.** `churchofbarbelo.org` needs registering before the three addresses in Enquiries work.
- **When the domain is live,** change the `og:url` and `og:image` addresses at the top of every page to it. They
  have to be full web addresses or shared links show no picture.
  Change the address in `404.html` (the `<base>` line), `sitemap.xml` and `robots.txt` too. Search engines only read
  `robots.txt` once the site has its own domain.

## Keeping the policies true

The policies describe how things are now, so change them **before** any of these: starting a newsletter, taking
donations, meeting in person, working with children, adding a form or visitor statistics, or registering as a charity.
Update the date at the top of the page each time, and read Safeguarding through once a year.

## The lineage map

`lineage-map.svg` is the picture used in the paper. `lineage-map.html` holds its own copy of the same drawing, and
`Before_the_Umbrella.docx` has it as a picture. If one changes, change all three.

## Files

The pages are `index.html`, `teaching.html`, `beliefs.html`, `name.html`, `faq.html`, `resources.html`, `news.html`,
`enquiries.html`, `who-we-are.html`, `union-of-souls.html`, `before-the-umbrella.html` and `lineage-map.html`, with the policies in `privacy.html`, `safeguarding.html`,
`conduct.html`, `terms.html` and `accessibility.html`. `404.html` is what GitHub shows for a missing page. Each carries its own styles. `news.json` is the notices feed, shown on `news.html`.
Everything else is images and the downloadable paper.
