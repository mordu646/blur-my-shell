# Ruhiger anmelden

🇬🇧 [English version](smoother-login.md)

Nach dem Anmelden ruckelte GNOME genau dann, wenn der Desktop erschien. Ohne die **Pop-ups** in Blur my Shell war es viel besser, aber dann fehlte den Menüs das Milchglas. Dieser Fork behält beides.

## Die Ursache

Blur my Shell wartet, bis GNOMEs Startanimation vorbei ist, und richtet dann das meiste auf einmal ein. Allein bei den Pop-ups heißt das: die Oberfläche neu gestalten und jedes vorhandene Menü vorbereiten, in unserem Test 24 Flächen. So lange zeichnet GNOME nichts, und das Bild hängt genau dann, wenn der Desktop da ist.

Das passiert einmal pro Anmeldung. Danach ist alles fertig, deshalb ruckelt im Alltag nichts.

## Die Änderung

| | Original | Dieser Fork |
|---|---|---|
| **Wann** | Wenn der Desktop da ist | Am Anfang der Anmeldung, solange der Bildschirm noch dunkel ist |
| **Wie** | Alle Menüs auf einen Schlag | Ein Menü nach dem anderen, wenn GNOME gerade nichts zu tun hat |

Aussehen und Einstellungen bleiben gleich. Der Code steht in [`src/extension.js`](../src/extension.js) (wann) und [`src/components/popup/index.js`](../src/components/popup/index.js) (eins nach dem anderen).

## Was es bringt

So lange hing GNOME ab kurz vor dem Desktop, gemessen in einer getrennten Test-Sitzung mit GNOME 51.2 bei 2560x1600, nur mit dieser Erweiterung, je drei Anmeldungen (beim Pull Request fünf):

| | Wenn der Desktop erscheint | Direkt danach |
|---|---|---|
| Original (81) | 110, 112 und 115 ms | – |
| [Pull Request 1423](https://github.com/aunetx/blur-my-shell/pull/1423) | 36 bis 40 ms | 62 bis 67 ms |
| Dieser Fork | kein Hänger über 28 ms | kein Hänger über 28 ms |

Auf einem MacBook Pro 13" 2020 mit Fedora 45, zusammen mit [derselben Idee für Dash2Dock Lite](https://github.com/mordu646/dash2dock-lite), war noch ein Ruckler da, aber deutlich angenehmer als vorher.

## Die Nachteile

- **Die Arbeit verschwindet nicht.** Sie fällt jetzt in das Einblenden aus dem Dunkeln, das dadurch stärker ruckeln kann.
- **Sie passt nicht immer in die dunkle Phase.** Mit mehreren Erweiterungen oder bei einem langsameren Start kann ein Rest noch auf dem Desktop landen. Mit Blur my Shell, Dash2Dock Lite und drei weiteren Erweiterungen hatten 10 von 15 Test-Anmeldungen keinen Hänger auf dem Desktop. Die übrigen hatten ein bis zwei von bis zu 0,24 Sekunden.
- **Eine Vorsichtsmaßnahme fällt weg.** Das Original wartet wegen früherer Fehler, bis GNOME fertig geladen ist. Wir haben keinen davon gesehen, aber nur auf einem Gerät getestet.

Deshalb hat das Original die sanftere Fassung aus dem Pull Request übernommen (am 27. Dezember 2026, in Version 81 noch nicht enthalten): Sie lässt die Startanimation in Ruhe und richtet nur die Menüs erst direkt nach ihrem letzten Bild ein.

## Was getestet ist

- Sperren und Entsperren, und die Erweiterung aus- und wieder einschalten, auch während des Starts.
- **Nicht getestet:** mehrere Bildschirme und GNOME 46 bis 50.

## Installieren

Du brauchst `git`, `make`, `gettext` und `glib2-devel`:

```bash
git clone https://github.com/mordu646/blur-my-shell.git
cd blur-my-shell
make user-install
```

Danach ab- und wieder anmelden. Eine so installierte Fassung bekommt keine Updates von extensions.gnome.org. Zurück zum Original kommst du, indem du es dort neu installierst.

---
Die Idee kam von Nic (mordu). Blur my Shell ist von [aunetx und Mitwirkenden](https://github.com/aunetx/blur-my-shell) und steht unter der [GPL-3.0](../LICENSE).
