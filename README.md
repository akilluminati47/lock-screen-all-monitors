# Lock Screen All Monitors

Windhawk mod. Windows draws the lock screen on the main monitor only; the rest stay black. This fills every monitor at the lock and password screens, and they all change at once.

![The lock screen on two monitors: one video across both, moving with the mouse, with the water effect](https://raw.githubusercontent.com/akilluminati47/windhawk-mods/lock-screen-all-monitors-assets/lock-screen.gif)

- Wallpaper: Windows' own (Span-aware), one media across all monitors, or one per monitor
- Media is an image or a video (mp4, m4v, mov, wmv, mkv, webm, avi): videos loop without a gap, with no sound
- Mouse motion: every monitor moves together with the mouse
- Locking fades what was on your screen into the lock on every monitor (a secure screen saver's last frame too), never through black (a setting turns it off); signing in fades the lock out over the desktop once it's drawn
- The other monitors copy Windows' zoom and darkening when you click to sign in, on its timing
- Blur and darken, and a mouse effect: water, smoke or fire across all monitors, from low to very high detail, with your own smoke and fire colors
- Optional: set the real Windows lock picture, and a signed-out picture (put back when turned off)

Your Windows lock picture isn't changed unless you turn that on.

Per-monitor media comes with Display 1, 2 and 3 filled in: Display 1 is the main monitor, then the others from left to right. Text in brackets is a note for you, such as "Display 2 (HP M27h, HDMI 1)".

Install: paste `lock-screen-all-monitors.wh.cpp` into Windhawk → Create a new mod → Compile.

Password screen: add `LogonUI.exe` to Windhawk → Settings → Advanced settings → More advanced settings → **Process inclusion list**. Restart if it doesn't change.

MIT (see LICENSE).
