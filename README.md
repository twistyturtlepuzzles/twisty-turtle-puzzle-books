# Twisty Turtle Puzzle Books — official site (draft)

A static, crawlable site for the two live Twisty Turtle paperbacks. It exists so search engines and AI crawlers have a page they are allowed to read. Amazon’s `robots.txt` blocks many of those crawlers; this site does not.

**Do not create a GitHub repository or publish this site until Matt gives an explicit yes.** Publishing makes the pages public immediately.

Suggested public name: **Twisty Turtle Puzzle Books**. That wording, plus the short note in the footer, is there so “Twisty Turtle” is not confused with the 1982 Spear’s Games board game.

## What is in this folder

| File | Purpose |
|---|---|
| `index.html` | Home page, both books, series overview |
| `books/big-puzzle-adventure.html` | Book 1, with Book schema |
| `books/christmas-bible-puzzles.html` | Book 2, with Book schema |
| `faq.html` | Answers aimed at the AEO buyer questions, with FAQPage schema |
| `assets/` | CSS, OFL fonts (Fredoka and Nunito), cover and character images |
| `robots.txt` | Allows ordinary search bots and the major AI crawlers |
| `sitemap.xml` | Lists the four HTML pages |
| `llms.txt` | Plain-text fact sheet for AI crawlers |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll |

There is no build step. Open `index.html` in a browser to preview, or serve the folder locally with:

```bash
python3 -m http.server 8000 --directory /workspace/openaeo/fixes/site
```

Then visit http://127.0.0.1:8000/

## Replace the site URL before you upload

The pages, `robots.txt`, `sitemap.xml`, `llms.txt`, and the JSON-LD blocks use this placeholder:

```
https://twistyturtlepuzzles.github.io/twisty-turtle-puzzle-books
```

1. Choose a free GitHub username (or use one Matt already has).
2. Plan to name the repository `twisty-turtle-puzzle-books` (or change that part of the URL too).
3. Search this folder for `twistyturtlepuzzles` and replace it everywhere, including `robots.txt`, `sitemap.xml`, and `llms.txt`.

If the repository name is different, replace `twisty-turtle-puzzle-books` as well. Internal links between pages are relative and do not depend on the URL.

## Publish for free on GitHub Pages (only after Matt says yes)

GitHub Pages is free for a public repository. You do not need a paid plan or a custom domain.

1. Sign in at [https://github.com](https://github.com). Create a free account if needed.
2. Click **New repository**.
3. Repository name: `twisty-turtle-puzzle-books`.
4. Set it to **Public**. (A free private repo cannot use the free GitHub Pages hostname in the usual way.)
5. Do not add a README, `.gitignore`, or license in the setup screen — the site files already include what they need. Create the repository.
6. On the empty repo page, click **uploading an existing file**.
7. Drag in **the contents of this `site/` folder** (the HTML files, `assets/`, `robots.txt`, `sitemap.xml`, `llms.txt`, and `.nojekyll`), not the parent `fixes/` folder. Keep the same folder structure, including `books/` and `assets/`.
8. Commit the files to the `main` branch.
9. Open **Settings → Pages**.
10. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
11. Set the branch to **main** and the folder to **/ (root)**. Save.
12. Wait a minute or two. The Pages settings screen will show the live URL, which should be:

    `https://<username>.github.io/twisty-turtle-puzzle-books/`

13. Open that URL, click each page, and check the Amazon links, the [Linktree](https://linktr.ee/twistyturtlepuzzles), and the [free sample PDF](https://files.catbox.moe/of8x4a.pdf).

Official GitHub Pages help: [https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

A custom domain is optional and is not required. A domain you buy would cost money; skip it to keep this at $0.

## After the site is live

- Add the GitHub Pages URL to the Linktree (and, if you want, as the website on Author Central and the Facebook page).
- Point future Pinterest pins at the matching book page, or keep pointing them at Amazon.
- Re-check `robots.txt` and `sitemap.xml` in the browser: `.../robots.txt` and `.../sitemap.xml`.

## Facts used here

Book details were taken from the live Amazon listings on December 1, 2026, and from the book files. If a price or description on Amazon changes, update the matching sentences and the `offers.price` fields in the JSON-LD.
