---
title: Contributing
description: Every page has an Edit link — fix it on GitHub.
section: reference
weight: 20
---

This wiki is a [GitHub repository](https://github.com/rh1tech/frank-wiki) of Markdown files, shown on [frank2350.com/wiki](https://frank2350.com/wiki). Anyone can improve it.

## Fix a page

1. Click **Edit this page** at the bottom of the page.
2. GitHub opens the file. Make your change and propose it: GitHub forks the repository for you and opens a pull request.
3. Once it is merged, the site rebuilds with it in a minute or two.

## Add a page

Add a Markdown file under `content/`, with a header like:

```yaml
---
title: My page
description: One line for the wiki's front page.
section: using
weight: 10
---
```

`section` puts the page in one of the wiki's sections: `start` (basics), `using` (using a board), `programming`, `firmware` (firmware development) or `reference`; `weight` is its place there.

Translations sit next to the English page: `my-page.ru.md`, `my-page.de.md`, `my-page.uk.md`, `my-page.be.md`, `my-page.el.md`, `my-page.bg.md`.

## Write well

- Short sentences, concrete facts, the exact names of boards, files and buttons.
- One topic per page; link to the board guides on [frank2350.com](https://frank2350.com) instead of copying them.
