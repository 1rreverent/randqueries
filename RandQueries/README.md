# RandQueries

A Quarto blog with KaTeX math rendering, designed for free hosting on GitHub Pages.

## Publish it

1. Create a **public** GitHub repository named `RandQueries`.
2. Upload/push all files in this folder to the repository's `main` branch.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment → Source**, choose **GitHub Actions**.
5. Open the **Actions** tab. The `Publish RandQueries` workflow will render the Quarto site and deploy it.

Your site will normally appear at:

`https://YOUR-USERNAME.github.io/RandQueries/`

No local Quarto installation is required for publishing; GitHub Actions installs Quarto and renders the site.

## Write a new post

Create a folder such as:

`posts/my-new-post/index.qmd`

Example:

```markdown
---
title: "A random query"
date: 2026-08-08
categories: [probability]
---

Inline math: $E[X] = \mu$.

Display math:

$$
\operatorname{Var}(X) = E[X^2] - E[X]^2.
$$
```

Push the change to `main`; the workflow republishes the blog automatically.
