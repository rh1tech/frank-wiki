<a href="https://frank2350.com/"><img src="https://raw.githubusercontent.com/rh1tech/frank/master/.github/frank-banner.svg" alt="FRANK: small boards that run old computers and consoles. frank2350.com, rh1.tech, by Mikhail Matveev" width="100%"></a>

<p align="center"><a href="https://frank2350.com/"><b>frank2350.com</b></a> · <a href="https://frank2350.com/firmware">All firmware</a> · <a href="https://rh1.tech/">rh1.tech</a></p>

# frank-wiki

The FRANK wiki: boards, firmware and how-tos for [FRANK](https://frank2350.com), the RP2350 retro
platform. Plain Markdown pages, shown at **[frank2350.com/wiki](https://frank2350.com/wiki)** in
English, Russian, German, Ukrainian, Belarusian, Greek and Bulgarian.

## Edit

Every wiki page has an **Edit this page** link: change it on GitHub and open a pull request. Once
it is merged, `.github/workflows/publish.yml` rebuilds frank2350.com with it, in a minute or two.

- `content/<page>.md` is a page; its translations sit next to it: `<page>.ru.md`, `<page>.de.md`,
  `<page>.uk.md`, `<page>.be.md`, `<page>.el.md`, `<page>.bg.md`. `content/index.md` is the wiki's front page.
- The header holds `title`, a one-line `description` (shown on the front page), `section` (the
  wiki's section: `start`, `using`, `programming`, `firmware` or `reference`) and `weight` (the
  order in it); translations need only `title` and `description`.
- The pages of the SDK (rh1tech/murr) and frank-dev are written in those repositories, in
  English; their translations are here, as `<page>.<lang>.md` with `source:` (the English they
  were made from).
- Link to another page by its name: `[Boards](boards)`, `[Board codes](boards#board-codes)`.
- Notes and warnings: `> [!NOTE]` and `> [!WARNING]`, as on GitHub.

See [Contributing](https://frank2350.com/wiki/contributing).
