---
title: Mitmachen
description: Jede Seite hat einen Bearbeiten-Link — korrigiere sie auf GitHub.
---

Dieses Wiki ist ein [GitHub-Repository](https://github.com/rh1tech/frank-wiki) aus Markdown-Dateien, angezeigt auf [frank2350.com/wiki](https://frank2350.com/de-de/wiki). Jeder kann es verbessern.

## Eine Seite korrigieren

1. Klicke unten auf der Seite auf **Diese Seite bearbeiten**.
2. GitHub öffnet die Datei. Mach deine Änderung und schlage sie vor: GitHub forkt das Repository für dich und öffnet einen Pull Request.
3. Nach dem Merge baut sich die Website in ein, zwei Minuten damit neu.

## Eine Seite hinzufügen

Lege eine Markdown-Datei unter `content/` an, mit einem Kopf wie:

```yaml
---
title: Meine Seite
description: Eine Zeile für die Startseite des Wikis.
section: using
weight: 10
---
```

`section` ordnet die Seite einem Bereich des Wikis zu: `start` (Grundlagen), `using` (eine Platine benutzen), `programming` (Programmieren), `firmware` (Firmware-Entwicklung) oder `reference` (Nachschlagen); `weight` ist ihr Platz darin.

Übersetzungen liegen neben der englischen Seite: `my-page.ru.md`, `my-page.de.md`, `my-page.uk.md`, `my-page.be.md`, `my-page.el.md`, `my-page.bg.md`.

## Gut schreiben

- Kurze Sätze, konkrete Fakten, die genauen Namen von Platinen, Dateien und Tasten.
- Ein Thema pro Seite; verlinke die Platinen-Anleitungen auf [frank2350.com](https://frank2350.com/de-de), statt sie zu kopieren.
