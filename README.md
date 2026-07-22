# josephsakowuah.com

Personal academic website, built with [Quarto](https://quarto.org).

## Files

| File | Purpose |
|------|---------|
| `_quarto.yml` | Site configuration: navbar, theme, layout, custom domain resource |
| `index.qmd` | Home page (headshot and bio) |
| `research.qmd` | Research |
| `projects.qmd` | Projects |
| `teaching.qmd` | Teaching |
| `contact.qmd` | Contact |
| `styles.css` | All styling. Edit the variables at the top to restyle the whole site |
| `CNAME` | Holds the custom domain so it survives every re-render |

## Build and preview locally

Install Quarto once from <https://quarto.org/docs/get-started/>. Then, from this folder:

```bash
quarto preview     # live preview in the browser, reloads as you edit
quarto render      # build the static site into _site/
```

No R packages are required, since the pages contain no executable code. If you later add R chunks, `quarto render` will run them.

## Add your photo

Drop a `headshot.jpg` into this folder, then in `index.qmd` replace the initials block with the commented image block already shown there.

## Fill in the placeholders

In `contact.qmd`, update the email address and the Google Scholar and CV links. The CV link can point to a `cv.pdf` you place in this folder.

## Publish to GitHub Pages with the custom domain

1. Create a GitHub repository and push these files to it.
2. From this folder, run:

   ```bash
   quarto publish gh-pages
   ```

   This builds the site and pushes it to a `gh-pages` branch. The `CNAME` file
   is copied into the output automatically, so the custom domain sticks.

3. At your domain registrar, open the DNS settings for `josephsakowuah.com`
   and point it at GitHub Pages:

   - Four `A` records for the apex domain `@`:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One `CNAME` record for `www` pointing to `YOUR-USERNAME.github.io`

4. In the repository, open **Settings > Pages**, confirm the custom domain
   reads `josephsakowuah.com`, and enable **Enforce HTTPS** once the
   certificate is issued.

DNS changes can take up to a day to propagate. After the first publish, every
update is just `quarto render` (to check locally) followed by
`quarto publish gh-pages`.
