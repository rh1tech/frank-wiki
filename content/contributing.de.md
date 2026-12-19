---
title: Mitmachen
description: Jede Seite hat einen Bearbeiten-Link — korrigieren Sie sie auf GitHub.
weight: 6
---

Dieses Wiki ist ein [GitHub-Repository](https://github.com/rh1tech/frank-wiki) aus Markdown-Dateien, angezeigt auf [frank2350.com/wiki](https://frank2350.com/de-de/wiki). Jeder kann es verbessern.

## Eine Seite korrigieren

1. Klicken Sie unten auf der Seite auf **Diese Seite bearbeiten**.
2. GitHub öffnet die Datei. Nehmen Sie die Änderung vor und schlagen Sie sie vor: GitHub forkt das Repository für Sie und öffnet einen Pull Request.
3. Nach dem Merge übernimmt die Website die Änderung innerhalb einer halben Stunde.

## Eine Seite hinzufügen

Legen Sie eine Markdown-Datei unter `content/` an, mit einem Kopf wie:

```yaml
---
title: Meine Seite
description: Eine Zeile für die Startseite des Wikis.
weight: 10
---
```

Übersetzungen liegen neben der englischen Seite: `my-page.ru.md`, `my-page.de.md`, `my-page.uk.md`, `my-page.be.md`.

## Gut schreiben

- Kurze Sätze, konkrete Fakten, die genauen Namen von Platinen, Dateien und Tasten.
- Ein Thema pro Seite; verlinken Sie die Platinen-Anleitungen auf [frank2350.com](https://frank2350.com/de-de), statt sie zu kopieren.
