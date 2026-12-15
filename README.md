# Personal website — Guillermo Gómez de Salazar

Static bilingual website (Spanish / English). No Jekyll, build step, runtime JavaScript or third-party assets. The two HTML files share `assets/style.css`.

## Publish

Copy the contents of this folder (including `.nojekyll`) to the root of your GitHub Pages repository. In Settings > Pages, choose Deploy from a branch, select your branch and `/ (root)`. For a personal site, the repository is named `<username>.github.io`.

## After the final public URL is known

- Add an absolute canonical URL and absolute reciprocal `hreflang` URLs to both HTML pages (Spanish homepage URL and English `en.html` URL).
- Add `og:url` and an absolute `og:image` URL, and use absolute URLs for the JSON-LD page/person identifiers and image.
- Create `sitemap.xml` with those two canonical URLs and reference its absolute URL in `robots.txt` (the robots file must be at the host root for crawler directives).
- Update relative links in `llms.txt` to absolute public URLs if desired; this experimental file is not a ranking guarantee.
- Verify the live HTTPS URLs, submit the sitemap in Search Console, and test the site in Safari on Mac/iPhone.
- The current robots policy permits crawling, including training crawlers by default. Review separately if you want to opt out of training while allowing search.

## Content maintenance

Keep ES and EN pages aligned when changing content. The notebook has no published posts yet. No private CV or personal phone/address is included. Only publish client details and metrics cleared for public use. Confirm the exact UiPath solutions architecture credential name before expanding the credentials section.

The site uses a system font fallback stack rather than downloading a font; typography can vary across devices.
