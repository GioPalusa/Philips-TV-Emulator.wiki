# Google TV Home on the physical Philips TV

Last updated: **21 October 2026**. Target: **Philips 55OLED803/12**, TPM171E / MediaTek MT5891.

## What has actually changed

An adapted, locally signed **Google TV Home launcher** is installed on the real TV and selected as its Home screen. The current launcher implementation is based on **1.0.877433387**. Its local version code remains **174690** for reversible lab updates; this is not Google's official version identity or an official Philips update.

The TV still runs **Android 8 / API 26**, firmware **TPM171E_R.107.001.143.000**, with its existing 32-bit Android environment. This work has not installed a newer Android system, flashed firmware, unlocked the bootloader, or rooted the TV. Philips' native TV, HDMI, picture, sound and Ambilight services remain the underlying implementation.

Google TV Home currently runs in its **Basic / signed-out mode**. Existing Google account use in native Play Store and Assistant is separate from signing into the adapted Home itself. Full Google TV account setup and personalized Home recommendations remain unresolved.

This page describes physical-TV work. The [emulator development history](Development-History) remains a separate record; a successful emulator test is not proof of complete Philips hardware fidelity.

## Verification status

| Feature | Evidence | Boundary |
| --- | --- | --- |
| Google TV opens from Home; Back stays within the intended Home flow | Earlier physical launcher tests; preferred Home preserved through the latest installation | Does not mean Google TV replaces the native cold-boot source policy |
| HDMI 1 Apple TV picture, sound and Ambilight | Owner confirmed during newer-launcher physical trials | Not a complete regression suite after every later UI-only patch |
| Apple TV remote wakes TV and shows Apple TV | Owner confirmation plus HDMI-triggered wake telemetry in short standby tests | Long standby and intermittent historical wake failures are not declared fixed |
| Resume last source after a full restart | Observed on the TV and explicitly selected by the owner as the desired behavior | Home button opens Google TV; no boot helper or forced Home-on-boot policy was added |
| Native Play Store works with the existing account | Owner browsed the catalog successfully during the newer-launcher trial | Native Play Store login does not establish adapted Home login; not rerun after every later UI patch |
| Native Assistant opens Plex | Owner used the Philips remote microphone and confirmed the result | Native Assistant remains separate from Home authorization |
| Native channel customization is reachable | Physical native channel editor opened and Back returned to Google TV | This edits original Android TV channel rows; it is not a new Google TV channel-feed integration |
| Settings focus and notification panel | Physical directional-focus, OK, native Settings and Back checks; a real system notification displayed | Arbitrary third-party notification display is not established |
| Spotify focus no longer opens a Home-app chooser | Owner reproduced the original fault, then confirmed the fix on the real TV | Confirms focus behavior, not Spotify playback |
| Long OK opens the app menu and pins an app to the upper row | Owner confirmed both on the final installed build | Physical acceptance currently covers long OK and pinning |
| Move left/right, unpin, cancel, retained focus and saved ordering after Home process restart | API 26 emulator UI tests with owned app fixtures | These paths have not each received separate physical-TV acceptance |
| HDMI/app audio handoff | Controlled comparisons sometimes reproduced overlapping Apple TV and Plex audio; later clean repeats also occurred | No demonstrated audio-code fix or claim of reliable resolution |
| Signed-in Google TV Home and completed Google TV setup | Not achieved | Account authorization and legacy setup compatibility remain open |

## 1. Settings focus and notifications

The initial problem was that merely moving focus onto the settings/notification area opened native Settings immediately. That bypassed the intended notification panel.

The adapted launcher now separates focus from activation:

- Directional navigation selects the combined dashboard/notification control.
- OK opens the Google TV dashboard.
- The dashboard's Settings action opens the retained Philips settings screen.
- Back returns to Google TV Home.

The Basic-mode dashboard was also made visible after its layout is ready. Notification access was granted to the newer Home listener while preserving the original TV recommendations listener. Both were observed bound. A real system notification about developer options was visible on the physical TV; the earlier emulator notification fixture alone was not counted as a successful notification-display test.

## 2. Spotify focus crash

The owner reported that highlighting Spotify, without OK, opened Android's choice of Home app.

Physical logs showed that this was a **launcher text-layout crash**, followed by the native system requesting Home again. The failing call was:

`StaticLayout.Builder.setUseLineSpacingFromFallbacks(boolean)`

That API is unavailable on Android 8. The stack passed through the launcher's synthetic API bridge and `ImageWithTextCardView.onMeasure`. Spotify's own launch activity resolved correctly.

The bridge now returns the original builder below API 28 and retains the original call on supported Android versions. The actual bridge reproduced the missing-method error in an API 26 emulator before the fix and returned the builder after it. The owner subsequently confirmed on the TV: **“Ja, Spotify markeras utan dialog.”** The launcher process remained running after that test.

## 3. Long OK, pinning and app order

The Basic Home app presenters disabled long-click editing. Their existing order came from offline/OEM customization, and simply enabling the generic long-click flag did not connect a usable app-order editor.

An owned Basic-mode extension now provides a local app menu:

1. Highlight an app.
2. Hold **OK for about one second**. A short OK still opens the app.
3. Select **Fäst i övre raden / Pin to top row**.
4. Use **Flytta åt vänster/höger / Move left/right** to change order, or **Ta bort från övre raden / Remove from top row** to return the app to the app row.

The menu button also opens this menu on editable app cards. Native Home shortcuts remain available. A pinned app is moved into the upper row rather than duplicated. Order and pins are stored in app-private local preferences and do not require Google sign-in. Cancel does not save a change.

The implementation explicitly distinguishes short and long remote-key presses. This was necessary because the first default-View long-press trial still launched the app. Emulator acceptance used directional keys and OK, not only touch selection.

The owner confirmed on the installed physical TV: **“Menyn visas och appen fästs i övre raden.”** The process remained running. The emulator additionally verified move, unpin, cancel, focus retention, persistence after a Home process restart, and normal short-OK app launch. Persistence across a physical reboot or power loss is not yet separately verified. The extension does not cover generic MENU behavior on noneditable native Home shortcuts; an unrelated original API 28 menu-shortcut call remains outside this patch.

## 4. Google account and token investigation

The old Android TV Home is signed in and works. The adapted Home can now see the existing account, and its unchanged Google account-ID lookup succeeded on the real TV. This establishes account visibility, not complete service authorization.

A bounded diagnostic ran as the adapted Home's own Android UID and tested:

| Request | Physical result |
| --- | --- |
| Existing Google account visibility | One account visible |
| Google account-ID lookup | Passed |
| Launcher GoogleAuthUtil request for `userinfo.email` | Failed |
| Public Android AccountManager request for `userinfo.email` | AuthenticatorException |
| Public AccountManager request using the old Home's default scopes, `userinfo.email` plus `googleplay` | AuthenticatorException |

Google's service recorded three **`UNREGISTERED_ON_API_CONSOLE`** statuses concurrent with these token requests. The diagnostic only recorded result categories, counts and booleans; account names, account IDs and tokens were not written to its results. The temporary diagnostic app was removed, and the installed Home, Home preference and notification grants were verified preserved.

### Can the old Home's tokens simply be copied?

**Direct replay remains untested. No old Home token was obtained or copied.** Ordinary ADB `run-as` access was denied because the old Home is not debuggable, and its private app directory is protected. The bounded review of its account wrappers and exposed providers did not establish a supported token-sharing interface for our launcher.

A bearer token is not universally proven unusable elsewhere merely because an APK has a different signature. Its permitted scopes, expiry, renewal and the target service's separate application-credential checks matter. The experiment above instead establishes that the supported authenticator route did not provide this caller a usable token, including when requesting the old Home's scopes.

A properly registered Android OAuth client is a concrete next investigation for the public OAuth gate. It does not automatically provide Google's private launcher trust, Google TV feeds or setup services. No Google Cloud project/client has been created as part of these tests.

### Separate setup compatibility problem

Philips' original `com.google.android.tungsten.setupwraith` package **does exist**: version **2019030400 / O Release 03/04**. However, it does not resolve the newer launcher's `com.google.android.tvsetup.app.OFFLINE_MODE_EXIT` action and lacks the modern setup-provider contract found in the newer flow.

Consequently, completing full Google TV setup is a separate issue from account visibility and public OAuth. Changing a setup-complete flag would not establish successful authentication, terms acceptance or a genuine completed setup. The newer reference Google software stack also has newer Android/ABI requirements, so copying the whole stack is not an established Android 8 / ARMv7 solution.

## Installed build and rollback record

| Milestone | APK SHA-256 |
| --- | --- |
| Dashboard focus and notification fix | `77b01886a709d43117a51e9c6765a86f9bff974b8327995c7de4e22dc04b8a39` |
| Spotify text-layout compatibility fix | `c1d1cb7a560c16fb1442cb2fd981f18354cc32e946d35b9d1362b3e9f5405a8b` |
| **Current installed build: app menu and local ordering, including Spotify fix** | **`c86ba98a9edaa41c873f6d327808cef7613b63210a7897b27d5f78c09c47cc15`** |

Each physical installation followed explicit owner approval, verified the expected model and previous build, saved a matching backup, and staged a restore copy. The final app-menu installation returned success and its installed hash was verified. Preferred Home and notification-listener settings were preserved. Rollback is prepared; this is not a claim that a physical rollback of the final build has been performed.

The final app-order build changes the relevant launcher DEX, adds an owned helper DEX and regenerates signing/profile metadata. Its manifest, native libraries, other DEX and the Spotify compatibility fix are retained from the accepted base. Raw captures, APKs and account diagnostics remain local; this wiki publishes the findings and artifact identities, not account/device inventories, credentials or proprietary APK downloads.

## Evidence and related material

- [Earlier physical backport milestone in the source repository](https://github.com/GioPalusa/Philips-TV-Emulator/blob/main/outputs/philips-55oled803/google-tv/README.md) — the earlier launcher/Back milestone; the newer build status above supersedes it for the installed TV.
- [Earlier milestone commit 94ed593](https://github.com/GioPalusa/Philips-TV-Emulator/commit/94ed593).
- Local investigation records: `Analysis/UPGRADE_PROGRESS.md`; `latest-google-tv-api36/focus-probe/RESULT.md`; `spotify-focus-fix/RESULT.md`; `account-probe/account-reuse/RESULT.md`; `app-order/REPORT.md`, build/install records and UI acceptance results. These paths identify retained local evidence, not files claimed to be published in this repository.
- [Android AccountManager](https://developer.android.com/reference/android/accounts/AccountManager) — caller identity, account visibility and token requests.
- [Android account authenticator contract](https://developer.android.com/reference/android/accounts/AbstractAccountAuthenticator) — token/cache behavior and caller identity.
- [Google authorization setup](https://developer.android.com/identity/authorization) — Android OAuth package/signing identity and optional Play ownership verification.
- [Google TV app ordering documentation](https://support.google.com/googletv/answer/10050570) — standard Google TV behavior; our Basic-mode extension and its acceptance scope are described above.
