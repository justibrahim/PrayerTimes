# Prayer Times for Windows

A native Windows system-tray port of [tareq1988/prayer-times-macos](https://github.com/tareq1988/prayer-times-macos),
rebuilt for Windows in C#/.NET (WPF + a Windows Forms tray icon) instead of Swift/SwiftUI. Same idea —
next-prayer countdown in the tray, a glanceable popup, configurable calculation method, per-prayer
notifications, Adhan playback, and a few languages — different platform, different code.

## Project layout

```
PrayerKit/            Pure calculation engine (net8.0, no UI dependencies, runs on any OS)
PrayerKit.Tests/      xunit sanity tests for the calculator
PrayerTimesApp/        The actual tray app (net8.0-windows, WPF + NotifyIcon)
```

`PrayerKit` has zero Windows-specific dependencies, so you can build and test it on any machine with the
.NET SDK. `PrayerTimesApp` is Windows-only (it uses WPF and `System.Windows.Forms.NotifyIcon` for the
tray icon), so it needs to be built on Windows.

## Building

You'll need the [.NET 8 SDK](https://dotnet.microsoft.com/download). This project was authored in an
environment without Windows or the .NET SDK available, so **none of this code has been compiled yet** —
please build and smoke-test it yourself before relying on it. If `dotnet build` or `dotnet test` turns up
issues, they should be small (a typo, a missing using, a slightly-off API call) rather than structural —
the architecture and calculation math are sound, but a fresh pair of compiler eyes is genuinely needed here.

```powershell
# Calculation core — works on Windows, macOS, or Linux
cd PrayerKit.Tests
dotnet test

# The tray app — Windows only
cd PrayerTimesApp
dotnet run
```

Or just open `PrayerTimesWindows.sln` in Visual Studio 2022+ and run `PrayerTimesApp`.

The app has no main window — it starts directly in the system tray. Click the tray icon for the
glanceable popup, right-click for Settings and Quit.

## What's accurate vs. approximated

The calculation engine (`PrayerKit`) implements the standard sun-angle algorithm used by most open
prayer-time calculators — declination and equation-of-time from the sun's low-precision position,
then each prayer as the moment the sun crosses a given angle below (or, for Asr, above) the horizon.
A few methods are simplifications worth knowing about:

- **Diyanet** is approximated with Muslim-World-League-like angles (18°/17°). The real Diyanet uses its
  own astronomical software; this will track closely but isn't guaranteed minute-accurate. If you need
  exact parity, switch to **Manual** mode and tune the angles against an official table for your city.
- **Umm al-Qura**'s Isha is fixed at 90 minutes after Maghrib. The official convention switches to 120
  minutes during Ramadan — that seasonal switch isn't auto-detected; use Manual mode during Ramadan if
  it matters to you.
- **Moonsighting Committee Worldwide** only implements the base 18°/18° angles, not their full seasonal
  Shafaq adjustment.
- High-latitude handling (the Angle-Based / Seventh-of-Night / Middle-of-Night rules) degrades gracefully
  near the poles but doesn't attempt anything fancier than those three standard fallbacks.

None of this has been checked against an official published table — `PrayerKit.Tests` only checks
internal consistency (times are chronologically ordered, Hanafi Asr is later than Standard, etc.), not
agreement with any specific authority's printed times. If precision matters for your use case, spot-check
a few dates against a trusted local source.

## What's intentionally not bundled

- **No Adhan audio.** Settings lets you pick any mp3/wav file you have the rights to use; nothing ships
  by default. The app makes sound out of the box via the Windows system "Exclamation" sound for ordinary
  notifications — full Adhan playback just needs a file path.
- **No app icon.** `Assets/icon.ico` is empty (see the README inside that folder); the app runs fine with
  a default system icon until you drop one in.
- **No auto-update.** The macOS app uses Sparkle; there's no equivalent wired up here. For real
  auto-updates, look at [Velopack](https://github.com/velopack/velopack) or
  [Squirrel.Windows](https://github.com/Squirrel/Squirrel.Windows) and point it at your GitHub Releases.

## Notable design choices

- **Location detection** uses free IP-based geolocation (city-level, not GPS) since unpackaged Win32
  desktop apps don't have a low-friction equivalent to macOS's CoreLocation. Manual latitude/longitude
  entry is the precise default; auto-detect is just a convenient starting point. The free endpoint used
  (`ip-api.com`) is plain HTTP, not HTTPS — fine for a rough location guess, but swap providers if that's
  a concern for you.
- **Notifications** use the tray icon's classic balloon-tip API rather than the newer Windows toast APIs.
  Windows 10/11 renders balloon tips as real Action Center toasts anyway, and the older API works from a
  plain unpackaged .exe with no MSIX/app-identity requirements — the newer toast APIs generally need one.
- **Time zone handling** recomputes the UTC offset from the system's local time zone on every calculation
  rather than storing a fixed offset, so daylight-saving transitions are always handled correctly without
  needing your own DST table.
- **Localization** uses culture-suffixed `.resx` files (`Strings.ar.resx`, `Strings.tr.resx`,
  `Strings.bn.resx`) read at runtime via `ResourceManager`, rather than the Visual-Studio-only
  strongly-typed designer class — that keeps `dotnet build` from the command line sufficient, with no
  IDE-only build step required.

## Translations

English, Arabic (RTL), Turkish, and Bengali are included as a starting point — best-effort translations
of the UI chrome, not professionally reviewed. Turkish prayer labels intentionally use Diyanet's own
column names (İmsak, Güneş, Öğle, İkindi, Akşam, Yatsı) rather than transliterating "Fajr" etc., since
that matches local convention. Corrections and additional languages are easy to add: copy
`Resources/Strings.resx`, rename with the right culture suffix, and translate the values.

## License

The original macOS project is MIT-licensed. This Windows port is original C# code written from scratch
against the same feature set and the same well-known, publicly-documented prayer-time calculation
algorithm — no Swift source was copied.
