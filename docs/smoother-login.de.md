# Ruhiger anmelden

🇬🇧 [English version](smoother-login.md)

Nach dem Anmelden ruckelte GNOME genau dann, wenn der Desktop erschien. Ohne die **Pop-ups** in Blur my Shell war es viel besser, aber dann fehlte den Menüs das Milchglas. Dieser Fork behält beides.

## Die Ursache

Blur my Shell wartet, bis GNOMEs Startanimation vorbei ist, und richtet dann alles auf einmal ein. Bei den Pop-ups heißt das: die Oberfläche neu gestalten und jedes vorhandene Menü vorbereiten, in unserem Test 24 Flächen. So lange zeichnet GNOME nichts, und das Ende der Animation hängt.

Das passiert einmal pro Anmeldung. Danach ist alles fertig, deshalb ruckelt im Alltag nichts.

## Die Änderung

| | Vorher | Jetzt |
|---|---|---|
| **Wann** | Genau wenn der Desktop erscheint | 0,8 Sekunden später |
| **Wie** | Alle Menüs auf einen Schlag | Ein Menü nach dem anderen, wenn GNOME gerade nichts zu tun hat |

Ein Menü, das du in den ersten 0,8 Sekunden öffnest, ist noch nicht unscharf und wird es, während es offen ist. Aussehen und Einstellungen bleiben gleich.

Der Code steht in [`src/extension.js`](../src/extension.js) (die Wartezeit) und [`src/components/popup/index.js`](../src/components/popup/index.js) (eins nach dem anderen).

## Was es bringt

So lange hing GNOME, gemessen in einer getrennten Test-Sitzung mit GNOME 51.2 bei 2560x1600, je drei Durchläufe:

| | Wenn der Desktop erscheint | 0,8 Sekunden später |
|---|---|---|
| Original | 115, 122 und 231 ms | – |
| Dieser Fork | 37, 38 und 40 ms | 51, 57 und 58 ms |

Der Rest verschwindet nicht, er rückt in einen Moment, in dem sich nichts bewegt. Auf einem MacBook Pro 13" 2020 mit Fedora 45 lief das Anmelden deutlich ruhiger.

Auch getestet: Sperren und Entsperren, ein Menü öffnen, bevor seine Unschärfe fertig ist, und die Erweiterung mitten im Einrichten ausschalten. Nicht getestet: GNOME 46 bis 50.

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
