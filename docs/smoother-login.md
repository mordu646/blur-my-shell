# A smoother login

🇩🇪 [Deutsche Version](smoother-login.de.md)

After logging in, GNOME stuttered just as the desktop appeared. With Blur my Shell's **Popups** turned off it was much better, but then the menus lost their frosted glass. This fork keeps both.

## The cause

Blur my Shell waits until GNOME's startup animation is over and then sets everything up at once. For the popups that means restyling the interface and preparing every menu that exists, 24 surfaces in our test. GNOME draws nothing during that time, so the end of the animation hangs.

It happens once per login. After that everything is ready, which is why nothing stutters in daily use.

## The change

| | Before | Now |
|---|---|---|
| **When** | Right as the desktop appears | 0.8 seconds later |
| **How** | All menus in one go | One menu at a time, while GNOME has nothing else to do |

A menu opened in the first 0.8 seconds has no blur yet and gets it while it is open. The look and the settings stay the same.

The code is in [`src/extension.js`](../src/extension.js) (the delay) and [`src/components/popup/index.js`](../src/components/popup/index.js) (one at a time).

## What it brings

How long GNOME hung, in a separate GNOME 51.2 test session at 2560x1600, three runs each:

| | As the desktop appears | 0.8 seconds later |
|---|---|---|
| Original | 115, 122 and 231 ms | – |
| This fork | 37, 38 and 40 ms | 51, 57 and 58 ms |

The rest does not go away, it moves to a moment when nothing is moving. On a MacBook Pro 13" 2020 with Fedora 45 the login was clearly smoother.

Also tested: locking and unlocking, opening a menu before its blur is ready, and turning the extension off in the middle of the setup. Not tested: GNOME 46 to 50.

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
