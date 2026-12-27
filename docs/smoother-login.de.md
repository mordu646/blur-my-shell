# Ruhiger anmelden

🇬🇧 [English version](smoother-login.md)

Nach dem Anmelden ruckelte GNOME genau dann, wenn der Desktop erschien. Ohne die **Pop-ups** in Blur my Shell war es viel besser, aber dann fehlte den Menüs das Milchglas. Dieser Fork behält beides.

## Die Ursache

Blur my Shell (Version 81) wartet, bis GNOMEs Startanimation vorbei ist, und richtet dann das meiste auf einmal ein. Allein bei den Pop-ups heißt das: die Oberfläche neu gestalten und jedes vorhandene Menü vorbereiten, in unserem Test 24 Flächen. So lange zeichnet GNOME nichts, und das Bild hängt genau dann, wenn der Desktop da ist.

Das passiert einmal pro Anmeldung. Danach ist alles fertig, deshalb ruckelt im Alltag nichts.

## Die Änderung

| | Original (81) | Dieser Fork |
|---|---|---|
| **Wann** | Wenn der Desktop da ist | Am Anfang der Anmeldung, während GNOMEs Startanimation |
| **Wie** | Alle Menüs auf einen Schlag | Ein Menü nach dem anderen, wenn GNOME gerade nichts zu tun hat |

Aussehen und Einstellungen bleiben gleich. Der Code steht in [`src/extension.js`](../src/extension.js) (wann) und [`src/components/popup/index.js`](../src/components/popup/index.js) (eins nach dem anderen).

## Was es bringt

Gemessen am 27. Dezember 2026 in einer getrennten Test-Sitzung mit GNOME 51.2 bei 2560x1600. Gezählt sind Hänger von mehr als 28 ms auf dem Desktop:

| | Anmeldungen mit Hänger | Längster Hänger je Anmeldung |
|---|---|---|
| Original mit [Pull Request 1423](https://github.com/aunetx/blur-my-shell/pull/1423) | 20 von 20 | meist rund 60 ms, höchstens 94 ms |
| Dieser Fork | 0 von 20 | – |
| Dieser Fork mit dem [Fork von Dash2Dock Lite](https://github.com/mordu646/dash2dock-lite/blob/main/docs/smoother-login.de.md) und drei weiteren Erweiterungen | 0 von 15 | – |

Die ersten beiden Zeilen sind nur mit dieser Erweiterung gemessen. Version 81 hing in drei früheren Messungen jedes Mal 110 bis 115 ms.

Auf einem MacBook Pro 13" 2020 mit Fedora 45, zusammen mit dem Dock, war die Anmeldung deutlich ruhiger als vorher. Dort lief eine frühere Fassung dieser Änderung. Ein kleiner Ruckler ist geblieben. Die jetzige Fassung lief bisher nur in der Test-Sitzung.

## Die Nachteile

- **Die Arbeit verschwindet nicht.** Sie fällt jetzt in GNOMEs Startanimation, die dadurch stärker ruckeln kann. Zeigt schon der Anmeldebildschirm das Hintergrundbild, wie mit [Settle](https://github.com/mordu646/settle-lockscreen), ist das Bild da nicht dunkel, und du kannst es sehen. Beim Dock wurde es auf einem echten Rechner genau dadurch [schlimmer](https://github.com/mordu646/dash2dock-lite/blob/main/docs/smoother-login.de.md#was-nicht-geklappt-hat).
- **Eine Garantie ist es nicht.** Ist der Rechner beim Anmelden stark beschäftigt, landet ein Teil trotzdem auf dem Desktop.
- **Eine Vorsichtsmaßnahme fällt weg.** Das Original wartet wegen früherer Fehler, bis GNOME fertig geladen ist. Wir haben keinen davon gesehen, aber nur mit GNOME 51.2 getestet, nicht mit Dash to Dock und nicht nach dem Aufwachen aus dem Ruhezustand.

Deshalb hat das Original die sanftere Fassung aus dem Pull Request übernommen (am 27. Dezember 2026, in Version 81 noch nicht enthalten): Sie lässt die Startanimation in Ruhe und richtet nur die Menüs erst direkt nach ihrem letzten Bild ein.

## Was getestet ist

- Sperren und Entsperren, und die Erweiterung aus- und wieder einschalten, auch während des Starts. Die Schnelleinstellungen sehen genauso aus wie im Original.
- **Nicht getestet:** mehrere Bildschirme, Dash to Dock, Dash to Panel, Aufwachen aus dem Ruhezustand und GNOME 46 bis 50.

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
