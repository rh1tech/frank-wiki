# frank-wiki

The FRANK wiki, at **[wiki.frank2350.com](https://wiki.frank2350.com)**: boards, firmware and
how-tos for [FRANK](https://frank2350.com), the RP2350 retro platform. Markdown pages built with
[Hugo](https://gohugo.io/) and the [Hextra](https://imfing.github.io/hextra/) theme, in English,
Russian, German, Ukrainian and Belarusian.

## Edit

Every page has an **Edit this page** link: change it on GitHub and open a pull request. Pages live
in `content/`; a translation sits next to its English page (`page.ru.md`, `page.de.md`,
`page.uk.md`, `page.be.md`). See [Contributing](https://wiki.frank2350.com/docs/contributing).

## Build

```sh
hugo server          # http://localhost:1313, reloads as you edit
hugo --gc --minify   # the site into public/
```

Needs Hugo 0.146 or newer and Go (Hextra is a Hugo module). A push to `main` deploys
(`.github/workflows/deploy.yml`).
