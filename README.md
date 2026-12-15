# erikpetigura.com

The source for [www.erikpetigura.com](https://www.erikpetigura.com). It is a plain
[Jekyll](https://jekyllrb.com) site, hosted for free on GitHub Pages. GitHub rebuilds the
site automatically a minute or so after every change.

## How to make common updates

You can do all of these in the browser on github.com: open the file, click the pencil
icon, edit, and click **Commit changes**. You can also use the visual editor (below), or ask
Claude to do it.

| I want to… | Edit this |
|---|---|
| Write a blog post | Add a file to `_posts/` named `YYYY-MM-DD-short-title.md` (copy an existing post as a template) |
| Add, update or move a group member | `_data/group.yml`. Each person is one block; set `current: false` when they leave |
| Update the CV | Replace `files/petigura-cv.pdf` (keep the same name: **Add file → Upload files**) |
| Change the home page bio | `index.md` |
| Edit a research page | `exoplanet-demographics.md`, `exoplanet-composition.md`, `stellar-astrophysics.md`, `k2-science.md` |
| Change the research blurbs on the home page | `_data/research.yml` |
| Change the About page | `about-me.md` |
| Change the menu | `nav:` in `_config.yml` |
| Add a picture | Upload it to `assets/img/`, then write `![description](/assets/img/name.jpg)` |

### Writing (Markdown) cheat sheet

```markdown
## A heading

Plain paragraph. **Bold**, *italic*, [a link](https://example.com).

- a bullet
- another

![Alt text for the image](/assets/img/my-photo.jpg)
*A caption under the image.*
```

A figure with a caption (used on the research pages):

```liquid
{% include figure.html src="/assets/img/my-plot.png" caption="Caption text, [links](https://…) work." %}
```

### A new blog post

Create `_posts/2027-03-01-my-new-paper.md`:

```markdown
---
title: "My new paper is out"
date: 2027-03-01
---

First paragraph...
```

## Visual editor (optional)

If you'd rather not touch files, [Pages CMS](https://pagescms.org) is a free web editor that works
with this repository. Sign in with GitHub and pick this repository. It reads `.pages.yml` and gives
you forms for blog posts, pages and group members, with a rich-text editor and image uploads.

## Previewing locally (optional)

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Domain

The custom domain is set in the `CNAME` file and under **Settings → Pages** in this repository.
DNS for erikpetigura.com points at GitHub Pages. See GitHub's guide to
[managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
