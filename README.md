# PhonePeCompat 0.2.0

PhonePeCompat keeps PhonePe working normally on iOS 14.3, including when you send the app to the background and reopen it.

> **Important: PhonePeCompat alone is NOT enough.** On iOS 14.3 Taurine, PhonePe still shows a full-screen "jailbreak detected" warning with PhonePeCompat 0.2.0 alone. You must also install **Shadow** (`me.jjolano.shadow`) and enable PhonePe in Shadow — follow the full guide below.

Tested: PhonePe 5.7.00 (`com.phonepe.PhonePeApp`, build 1002), iPhone 12 mini (iPhone13,1), iOS 14.3 (18C66), Taurine (rootful), PhonePeCompat 0.2.0 + Shadow 3.7.6. Not tested on other app versions or builds. **Rootful only** — not for rootless jailbreaks.

## PhonePe on iOS 14 (PhonePeCompat + Shadow — full guide)

**PhonePeCompat 0.2.0 alone is NOT enough.** On iOS 14.3 Taurine, PhonePe
(`com.phonepe.PhonePeApp`) still shows a full-screen **"jailbreak detected"**
warning. The working fix is **PhonePeCompat 0.2.0 + Shadow** (jailbreak-detection
bypass, package `me.jjolano.shadow`) with per-app hooks enabled for PhonePe.

### Requirements

- Rootful jailbreak with MobileSubstrate (e.g. Taurine, iOS 14.3, `iphoneos-arm`).
- Shivnath Tweaks source: `https://mastershivnath007.github.io/tweaks-repo/` → PhonePeCompat 0.2.0
  ([v0.2.0 release](https://github.com/MasterShivnath007/phonepecompat/releases/tag/v0.2.0) · [repo](https://github.com/MasterShivnath007/phonepecompat)).
- **Shadow** from the official repo `https://ios.jjolano.me` (or the latest Shadow
  GitHub release). Do not sideload Shadow from random/unknown repos.
- **Keep A-Bypass disabled for PhonePe** (it does not work for PhonePe; with its
  license missing it crashes PhonePe at launch). Do not enable A-Bypass for PhonePe.

### Steps (noob-friendly)

1. Add both sources in Sileo: **Sources → +** → `https://mastershivnath007.github.io/tweaks-repo/`
   and `https://ios.jjolano.me`. Refresh.
2. Install or update **PhonePeCompat** (`com.shivnath.phonepecompat`) to **0.2.0**.
3. Install or update **Shadow** (`me.jjolano.shadow`).
4. Open **Settings → Shadow → Applications → PhonePe** → turn PhonePe **on**, and
   enable **all hooks** (filesystem, URL schemes, environment variables, dynamic
   libraries, DeviceCheck).
5. Make sure PhonePe is **not blocked from tweak injection**: if you use Choicy,
   allow tweak injection for PhonePe (or turn Choicy off for PhonePe). Shadow and
   PhonePeCompat must both be injected into PhonePe.
6. **Respring** the device.
7. Open **PhonePe**. The "jailbreak detected" screen should be gone and the app
   should work normally, including after backgrounding.

### Working configuration (verified on device)

- `Shadow.dylib` is loaded into PhonePe; `/var/mobile/Library/Preferences/me.jjolano.shadow.plist`
  contains `com.phonepe.PhonePeApp` with `App_Enabled=true` and hooks on
  (`Hook_Filesystem`, `Hook_URLScheme`, `Hook_EnvVars`, `Hook_DynamicLibraries`,
  `Hook_DeviceCheck`); `Global_Enabled=false`, so only the apps you list in Shadow
  are affected.
- PhonePeCompat 0.2.0 installed; its filter targets `com.phonepe.PhonePeApp`.
- A-Bypass disabled for PhonePe.

### Troubleshooting

- **Shadow missing / not loading:** reinstall Shadow from `https://ios.jjolano.me`
  and respring. Verify `/Library/MobileSubstrate/DynamicLibraries/Shadow.dylib`
  exists (with `Shadow.plist` next to it); on TweakInject jailbreaks also check
  `/usr/lib/TweakInject/Shadow.dylib`. A `.disabled` suffix on the file means it is
  not loading.
- **Still "jailbreak detected":** open Settings → Shadow → Applications → PhonePe
  and confirm it is enabled with all hooks; toggle PhonePe off/on, respring, and
  reopen PhonePe (force-close it from the app switcher first). Check with Filza
  that `me.jjolano.shadow.plist` includes `com.phonepe.PhonePeApp`.
- **PhonePe crashes at launch:** A-Bypass is enabled for PhonePe — disable it for
  PhonePe (or uninstall A-Bypass), respring, reopen PhonePe.
- **Tweaks don't seem to inject:** Choicy (or another injection blocker) may be
  blocking tweak injection into PhonePe — allow injection for PhonePe.
- **Old package:** make sure you installed PhonePeCompat 0.2.0 from the Shivnath
  Tweaks source, not an old PhonePeDiag build.
