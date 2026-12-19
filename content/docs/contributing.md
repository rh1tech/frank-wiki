---
title: Contributing
weight: 6
---

This wiki is a [GitHub repository](https://github.com/rh1tech/frank-wiki) of Markdown files, built with [Hugo](https://gohugo.io/). Anyone can improve it.

## Fix a page

1. Click **Edit this page** at the bottom of the page.
2. GitHub opens the file. Make your change and propose it: GitHub forks the repository for you and opens a pull request.
3. Once it is merged, the wiki rebuilds itself.

## Add a page

Add a Markdown file under `content/docs/`, with a front matter like:

```yaml
---
title: My page
weight: 10
---
```

Translations sit next to the English page: `my-page.ru.md`, `my-page.de.md`, `my-page.uk.md`, `my-page.be.md`.

## Write well

- Short sentences, concrete facts, the exact names of boards, files and buttons.
- One topic per page; link to the board guides on [frank2350.com](https://frank2350.com) instead of copying them.
