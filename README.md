# Lock Screen All Monitors

Windhawk mod. Windows draws the lock screen on the main monitor only; the rest stay black. This fills every monitor at the lock and password screens, and they all change at once.

- Wallpaper: Windows' own (Span-aware), one image across all, or one per monitor
- Mouse motion: every monitor moves together with the mouse
- The other monitors copy Windows' zoom and darkening when you click to sign in, on its timing
- Blur and darken, and a mouse effect: water, smoke or fire across all monitors
- Optional: set the real Windows lock picture, and a signed-out picture (put back when turned off)

Your Windows lock picture isn't changed unless you turn that on.

Install: paste `lock-screen-all-monitors.wh.cpp` into Windhawk → Create a new mod → Compile.

Password screen: add `LogonUI.exe` to Windhawk → Settings → Advanced settings → More advanced settings → **Process inclusion list**. Restart if it doesn't change.
