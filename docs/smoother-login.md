# A smoother login

🇩🇪 [Deutsche Version](smoother-login.de.md)

After logging in, GNOME stuttered just as the desktop appeared. With Blur my Shell's **Popups** turned off it was much better, but then the menus lost their frosted glass. This fork keeps both.

## The cause

Blur my Shell (version 81) waits until GNOME's startup animation is over and then sets up most of its blur at once. For the popups alone that means restyling the interface and preparing every menu that exists, 24 surfaces in our test. GNOME draws nothing during that time, so the picture hangs just as the desktop is there.

It happens once per login. After that everything is ready, which is why nothing stutters in daily use.

## The change

| | Original (81) | This fork |
|---|---|---|
| **When** | When the desktop is there | At the start of the login, during GNOME's startup animation |
| **How** | All menus in one go | One menu at a time, while GNOME has nothing else to do |

The look and the settings stay the same. The code is in [`src/extension.js`](../src/extension.js) (when) and [`src/components/popup/index.js`](../src/components/popup/index.js) (one at a time).

## What it brings

Measured on 27 December 2026 in a separate GNOME 51.2 test session at 2560x1600. Counted are hangs of more than 28 ms on the desktop:

| | Logins with a hang | Longest hang per login |
|---|---|---|
| Original with [pull request 1423](https://github.com/aunetx/blur-my-shell/pull/1423) | 20 of 20 | mostly around 60 ms, at most 94 ms |
| This fork | 0 of 20 | – |
| This fork with the [Dash2Dock Lite fork](https://github.com/mordu646/dash2dock-lite/blob/main/docs/smoother-login.md) and three more extensions | 0 of 15 | – |

The first two rows were measured with only this extension. In three earlier measurements, version 81 hung for 110 to 115 ms each time.

On a MacBook Pro 13" 2020 with Fedora 45, together with the dock, the login was clearly smoother than before. That was an earlier version of this change. A small stutter is left. The current version has only run in the test session so far.

## The downsides

- **The work does not go away.** It now falls into GNOME's startup animation, which can stutter more than before. If the login screen already shows the wallpaper, as with [Settle](https://github.com/mordu646/settle-lockscreen), the picture is not dark then and you can see it. For the dock, that is just what made it [worse](https://github.com/mordu646/dash2dock-lite/blob/main/docs/smoother-login.md#what-did-not-work) on a real computer.
- **It is no guarantee.** If the computer is very busy at login, some of it still reaches the desktop.
- **It gives up a precaution.** The original waits for GNOME to finish loading because of earlier bugs. We saw none of them, but we only tested GNOME 51.2, not with Dash to Dock and not after waking from sleep.

That is why the original took the gentler version from the pull request (merged on 27 December 2026, not in version 81 yet), which leaves the startup animation alone and only moves the menus to right after its last frame.

## What was tested

- Locking and unlocking, and turning the extension off and on, also during startup. Quick Settings looks exactly like in the original.
- **Not tested:** several monitors, Dash to Dock, Dash to Panel, waking from sleep, and GNOME 46 to 50.

## Install

You need `git`, `make`, `gettext` and `glib2-devel`:

```bash
git clone https://github.com/mordu646/blur-my-shell.git
cd blur-my-shell
make user-install
```

Then log out and back in. A version installed this way is not updated by extensions.gnome.org. To go back to the original, install it from there again.

---
The idea came from Nic (mordu). Blur my Shell is by [aunetx and contributors](https://github.com/aunetx/blur-my-shell), under the [GPL-3.0](../LICENSE).
