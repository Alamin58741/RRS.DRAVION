# Phone test checklist

Run these on the OPPO PLG110 (Android 17 / ColorOS) after installing the APK. No item below was device-tested before delivery.

1. **Crash test**
   - Open Dravion. Open Settings → Appearance.
   - Switch Theme / tabs / screens about 20 times. Press Back on every screen. Rotate the phone if rotation is enabled.
   - Open the app list, wait for it to load, then press Back out of the app.
   - Expected: no crash, especially no crash in `TabActivity.onDestroy`.

2. **Permissions loop test**
   - Kill Dravion. Keep Shizuku running but turn off Usage Access (or another required permission).
   - Launch Dravion. Expected: Permissions opens once and stays open. No flicker loop between Permissions and Main.
   - Approve Shizuku permission if the dialog appears. Expected: the status text updates; the screen stays open.
   - Tap **Continue**. Expected: Main opens once and does not bounce back to Permissions.
   - Open Permissions again and check granted rows: they stay visible as granted.

3. **Theme test**
   - Settings → Appearance → Theme: select Light, then Dark, then System.
   - Check Main, Settings, Permissions, Category detail, and Appearance each time.
   - Expected: every screen and the status/navigation bars follow the selected theme.

4. **AMOLED test**
   - Select Theme = Dark, AMOLED = ON. Expected: pure black backgrounds with readable text.
   - Select Theme = Light. Expected: the AMOLED row is dimmed, its subtitle says dark mode only, the switch is disabled, and the UI is light with no black backgrounds.
   - Select Theme = Dark again. Expected: AMOLED becomes available again.

5. **Dynamic Colors test (Android 12+)**
   - Appearance → Dynamic Colors = ON. Expected: accents and backgrounds change to the wallpaper palette on every Dravion screen.
   - Turn Dynamic Colors = OFF. Expected: the olive palette returns.
   - Try Dynamic Colors = ON together with AMOLED. Expected: backgrounds stay black and accents follow the system palette.

6. **Grid Density test**
   - Go to App List. Appearance → Grid Density: Compact, Default, Large, one by one.
   - Expected: the app list changes between 5, 4 and 3 columns immediately when you return, without restarting the app.

7. **Animation test**
   - Appearance → Animation Intensity: Low, Medium, High.
   - Open Settings / Permissions / Category / Appearance and press Back each time. Swipe between the two main pages.
   - Expected: Low = very short fade, Medium = slide, High = slide + fade/scale; tab swipe changes with the level.

8. **Language test**
   - Appearance → App Language: choose Bahasa Melayu. Expected: Dravion labels and toasts show Malay.
   - Choose বাংলা. Expected: Dravion labels show Bangla.
   - Kill and relaunch Dravion. Expected: the chosen language survives.
   - Try हिन्दी, العربية and 简体中文 to check layout and RTL. Known limit: Dravion-only strings fall back to English for these three; old app strings may change.
   - Return to System Default or English when done.

9. **Regression test**
   - App List: tap an app, change its refresh rate, then reopen the app. Expected: override is saved and used.
   - Home tab categories still show and open category detail.
   - Settings → Active Engine still toggles between Shizuku and Accessibility.
   - Settings → Battery & refresh still reads and saves battery limit and refresh method.
   - With Shizuku authorized, verify a refresh-rate change still works. With Usage Access granted, open an app and return to Dravion; foreground detection should still work.

10. **Appearance bottom sheet (new in this build)**
    - Settings → Appearance. Expected: the bottom sheet opens with visible theme,
      grid-density and animation segments, an AMOLED row, a Dynamic Colors row
      and an App Language row. Before this build it opened blank.
    - Tap a theme chip. Expected: it highlights and the app recreates with the
      new theme. The sheet must not stay blank and must not crash.
    - Tap a grid-density chip, go back to the app list. Expected: column count
      changes (5 / 4 / 3) immediately.
    - Tap an animation chip. Expected: page transitions change immediately.
    - Tap the AMOLED row (dark mode only). Expected: the switch toggles once per
      tap. It must not toggle on every unrelated tap.
    - Tap the App Language row. Expected: a single-choice dialog lists System
      Default plus the languages. Picking one applies it; Cancel closes cleanly.

11. **Permissions setup button**
    - With Shizuku authorized but WRITE_SECURE_SETTINGS not granted, open
      Permissions and tap the setup/continue button. Expected: a "Granting
      access via Shizuku…" toast and the permission is actually granted. Before
      this build the button opened the Shizuku app instead and never ran the
      grant command.
    - With Shizuku not authorized, the same button should open the Shizuku
      permission flow.

12. **Shizuku engine gating**
    - Settings → Active Engine → Shizuku, with Shizuku authorized but Usage
      Access off. Expected: a toast explains Usage Access is also needed and the
      Usage Access screen opens. The engine must not report ready.

## If something fails

Capture a log while repeating the failing step. On a PC: `adb logcat -s Dravion AndroidRuntime`. On the phone, use the log viewer in Apktool M / MT Manager if available. Send the crash stack and the exact step.
