# FMM27 Scout — Static Website Package

This is a complete static website. **There is no build step, package installation, or compilation required.** The homepage, separate information pages, guide articles, player profiles, CSS, JavaScript and database are all included.

## Publish with GitHub Pages

1. Download and extract `FMM27_Scout_Updated_Site.zip`.
2. Create a GitHub repository for the site.
3. Upload the **contents** of the extracted `FMM27_Scout_Updated` folder to the repository root. The repository root should contain `index.html`, `assets/`, `players/`, `guides/`, `about/`, `contact/`, `privacy-policy/`, `robots.txt` and `.nojekyll`.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/(root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The homepage will be at the URL GitHub provides.

The internal links and asset paths are relative, so the package supports both a root/custom-domain deployment and a GitHub Pages project URL such as `https://username.github.io/repository/`.

## Important files

- `index.html` — homepage with static Top 50 fallback content and interactive database views.
- `assets/app.js` — client-side search, filtering and database rendering.
- `assets/home.css` — consolidated homepage stylesheet.
- `assets/content.css` — stylesheet for static information, guide and player pages.
- `assets/database.json` — source player database used by the interactive tools.
- `players/` — static directory and 250 individual player profile pages.
- `guides/` — seven original scouting guides, each over 800 words.
- `robots.txt` — crawler access rules.
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing over the static files.

## Database integrity

The database file is preserved byte-for-byte from the previous package. Do not rename, edit or move `assets/database.json`; the interactive app loads it from that path.

## Sitemap and canonical URLs

A `sitemap.xml` and absolute canonical URLs are not included yet because the final public website domain was not supplied. Once the site is published and its final URL is known, those can be added with the correct hostname. Do not submit placeholder URLs to search engines.

## Contact and disclosures

The Contact page lists `zachfmyt@gmail.com`. The Privacy Policy describes the code included in this package; if you add advertising, analytics, forms, account features or other third-party scripts later, update the disclosures and any required consent controls before enabling them.
