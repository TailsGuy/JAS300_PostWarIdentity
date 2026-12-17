# Alembic Literature Assignment

A single-page Jekyll site using the [Alembic theme](https://github.com/daviddarnes/alembic), configured for GitHub Pages.

## What's included

- Alembic loaded as a remote theme (no need to copy the theme source into this repository).
- One article page in `index.md`.
- Kramdown footnote syntax and a Chicago-style notes/bibliography scaffold.
- Example instructions for images, captions, and hyperlinks.
- A GitHub Actions workflow that builds and deploys the site to GitHub Pages.
- No word counter, as requested.

## 1. Edit your article

Open `index.md` and replace the placeholder sections with your assignment. The entire article, notes, and bibliography can remain in this file.

### Footnotes

Kramdown supports footnotes. Add a marker in the text:

```markdown
This claim needs a citation.[^1]
```

Then define the note elsewhere on the page:

```markdown
[^1]: First Name Surname, *Book Title* (Publisher, year), 23.
```

For Chicago style, format the first note as a full note and later notes in the shortened form required by your instructor. Add full bibliographic entries under **Bibliography**. Check your course's Chicago edition/department requirements.

### Images

1. Add your image to `assets/images/`.
2. Insert Alembic's figure include in `index.md`:

```liquid
{% include figure.html
   image="/assets/images/example.jpg"
   caption="A descriptive caption and image credit."
   position="center"
%}
```

Remember to provide attribution and check image-use requirements.

### Links and quotations

```markdown
[Link text](https://example.com)

> A short block quotation from your source.
```

## 2. Publish with GitHub Pages

1. Create a new GitHub repository. A repository named `YOUR-USERNAME.github.io` publishes at `https://YOUR-USERNAME.github.io/`. A regular repository publishes at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
2. Upload the contents of this folder to the repository's **main** branch. Make sure `.github/workflows/pages.yml` is included.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **GitHub Actions** as the source.
5. Open the **Actions** tab and wait for the “Build and deploy Jekyll site” workflow to finish.
6. GitHub will show the published site URL under **Settings → Pages**.

### Important: project-site base URL

If you use a regular repository rather than `YOUR-USERNAME.github.io`, edit `_config.yml` and set:

```yaml
url: "https://YOUR-USERNAME.github.io"
baseurl: "/YOUR-REPOSITORY-NAME"
```

For a `YOUR-USERNAME.github.io` repository, leave `baseurl: ""`.

## 3. Preview locally (optional)

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open the local address printed by Jekyll (usually `http://127.0.0.1:4000`). Stop the server with `Ctrl+C`.

## 4. Before submitting

- Replace the site title, article title, author, and all placeholder text.
- Check the assignment's 2,000-word counting rules. This starter intentionally does not include an automatic word counter.
- Confirm whether footnotes and bibliography count toward the limit.
- Check all links, image credits, quotations, page numbers, and Chicago citation formatting.
- Preview the site on desktop and mobile.
