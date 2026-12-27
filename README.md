# justinqxia.com

My personal site. Plain HTML, CSS and JavaScript, with no framework and no build step.

The homepage tree is a tulip tree that follows the calendar. Press the ring to play the year, turn it to pick a day, or tap the date to return to today.

## Preview

```sh
npx wrangler dev
# or
bunx wrangler dev
```

Then open http://localhost:8787.

## Files

Everything in `public/` goes online. Nothing outside it does.

| Path          | What it is                                     |
| ------------- | ---------------------------------------------- |
| `index.html`  | Homepage, including the tree and its styles    |
| `writings/`   | List of posts, with one folder per post        |
| `page.css`    | Styles for the writings pages and the 404 page |
| `404.html`    | Shown for any address that doesn't exist       |
| `fonts/`      | Newsreader, hosted here                        |
| `preview.png` | Picture shown when a link is shared            |
| `favicon.svg` | Browser tab icon                               |
| `_headers`    | Cloudflare caching rules                       |
| `sitemap.xml` | List of pages for search engines               |

## Add a post

1. Copy an existing folder in `public/writings/` and name it with a short version of the title, like `my-new-post`.
2. Update the text, and the title, description, dates and addresses in the `<head>`.
3. Add it to `public/writings/index.html` and `public/sitemap.xml`.

## Format

```sh
bun fmt
```

## Deploy

Hosted on Cloudflare Workers. Pushing to `main` deploys the site, with no build command and `npx wrangler deploy` as the deploy command. `wrangler.jsonc` tells Cloudflare to serve `public/` and use the 404 page.
