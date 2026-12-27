# A smoother login

🇩🇪 [Deutsche Version](smoother-login.de.md)

After logging in, GNOME stuttered just as the desktop appeared. With Blur my Shell's **Popups** turned off it was much better, but then the menus lost their frosted glass. This fork keeps both.

## The cause

Blur my Shell waits until GNOME's startup animation is over and then sets up most of its blur at once. For the popups alone that means restyling the interface and preparing every menu that exists, 24 surfaces in our test. GNOME draws nothing during that time, so the picture hangs just as the desktop is there.

It happens once per login. After that everything is ready, which is why nothing stutters in daily use.

## The change

| | Original | This fork |
|---|---|---|
| **When** | When the desktop is there | At the start of the login, while the screen is still dark |
| **How** | All menus in one go | One menu at a time, while GNOME has nothing else to do |

The look and the settings stay the same. The code is in [`src/extension.js`](../src/extension.js) (when) and [`src/components/popup/index.js`](../src/components/popup/index.js) (one at a time).

## What it brings

How long GNOME hung from shortly before the desktop on, in a separate GNOME 51.2 test session at 2560x1600 with only this extension, three logins each (five for the pull request):

| | As the desktop appears | Right after that |
|---|---|---|
| Original (81) | 110, 112 and 115 ms | – |
| [Pull request 1423](https://github.com/aunetx/blur-my-shell/pull/1423) | 36 to 40 ms | 62 to 67 ms |
| This fork | no hang over 28 ms | no hang over 28 ms |

On a MacBook Pro 13" 2020 with Fedora 45, together with [the same idea for Dash2Dock Lite](https://github.com/mordu646/dash2dock-lite), a stutter was still there but clearly more pleasant than before.

## The downsides

- **The work does not go away.** It now falls into the fade-in from the dark, which can stutter more than before.
- **It does not always fit into the dark phase.** With several extensions, or on a slower start, some of it can still reach the desktop. With Blur my Shell, Dash2Dock Lite and three more extensions, 10 of 15 test logins had no hang on the desktop. The others had one or two, of up to 0.24 seconds.
- **It gives up a precaution.** The original waits for GNOME to finish loading because of earlier bugs. We saw none of them, but we tested only one machine.

That is why the original took the gentler version from the pull request (merged on 27 December 2026, not in version 81 yet), which leaves the startup animation alone and only moves the menus to right after its last frame.

## What was tested

- Locking and unlocking, and turning the extension off and on, also during startup.
- **Not tested:** several monitors, and GNOME 46 to 50.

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
