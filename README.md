# Lock Screen All Monitors

Windhawk mod. Windows draws the lock screen on the main monitor only; the rest stay black. This fills every monitor at the lock and password screens.

- Wallpaper: Windows' own (Span-aware), one image across all, or one per monitor
- Parallax: every monitor moves together with the mouse
- The other monitors copy Windows' zoom and darkening when you click to sign in, on its timing
- Blur (0 to 5) and darken, on the lock screen, the password screen or both
- Mouse effect: water, smoke or fire across all monitors
- Signed-out picture: its own picture after a sign-out or restart

Install: paste `lock-screen-all-monitors.wh.cpp` into Windhawk → Create a new mod → Compile.

Password screen: Windhawk only enters LogonUI when it's in the engine's own list. Add `LogonUI.exe` to `Include` in `HKLM\SOFTWARE\Windhawk\Engine\Settings` (names split by `|`), then restart.
