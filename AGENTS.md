# AGENTS.md

Concise guide for working on **Blinken**, a single-module Android app (`com.bammellab.blinken`) that acts as a software replacement for a hardware notification LED over the lock screen.

## 1. Build, Run, and Test Commands

Run from the repository root using the Gradle wrapper (`./gradlew` on Unix/Git Bash, `.\gradlew.bat` on Windows PowerShell). Requires Android SDK (`minSdk 24`, `compileSdk 37.1`, `targetSdk 36`) and JDK 17+ (Gradle daemon and CI use JDK 21; bytecode targets Java 11).

```bash
# Assemble debug APK
./gradlew assembleDebug

# Fast Kotlin compile check while iterating
./gradlew compileDebugKotlin

# Run all JVM unit tests
./gradlew testDebugUnitTest

# Run a single unit test class
./gradlew testDebugUnitTest --tests "com.bammellab.blinken.notification.NotificationFilterTest"

# Run instrumented tests (requires connected device/emulator)
./gradlew connectedDebugAndroidTest

# Build unsigned release APK (CI signs & publishes on v* tags via .github/workflows/release.yml)
./gradlew assembleRelease
```

### On-Device Verification Notes
- Package name and `applicationId` are both `com.bammellab.blinken`.
- Reinstalling via `installDebug` does not rebind `BlinkenListenerService`; force rebind with:
  `adb shell cmd notification disallow_listener com.bammellab.blinken/com.bammellab.blinken.notification.BlinkenListenerService` followed by `allow_listener`.
- USB-connected devices always report charging; use `adb shell dumpsys battery unplug` to test unplugged flashes, and always run `adb shell dumpsys battery reset` afterward.
- Releases: bump `versionCode` and `versionName` in `app/build.gradle.kts` (and update `README.md` status) before pushing a matching `vX.Y` tag.
- CI cleanup note (`.github/workflows/release.yml`): GitHub Actions currently warns on Node 20 deprecation across `actions/checkout@v4`, `actions/setup-java@v4` (migrate to `@v5`), `gradle/actions/setup-gradle@v4`, `r0adkll/sign-android-release@v1`, and `softprops/action-gh-release@v2.6.2` (check existing upstream tags before bumping).

## 2. Directory Layout & Architecture

Single Gradle module (`:app`), package-by-feature under `app/src/main/java/com/bammellab/blinken/`:

- `MainActivity.kt` — Single entry activity hosting `SettingsScreen` directly (no `NavHost`, no ViewModel layer).
- `notification/` — System integration & scheduling:
  - `BlinkenListenerService.kt` — `NotificationListenerService`; listens for allowlisted notifications, reconciles active notifications on connect and screen-off/power changes, registers dynamic receiver for `ACTION_SCREEN_OFF`, `ACTION_USER_PRESENT`, `ACTION_POWER_CONNECTED`, and `ACTION_POWER_DISCONNECTED`.
  - `FlashTrigger.kt` — Posts silent, `IMPORTANCE_HIGH`, `VISIBILITY_SECRET` full-screen-intent notifications (3s timeout) to launch `FlashActivity`; `flashSuppressedReason()` is the single suppression choke point (active unlocked use, active/ringing call, or 30s user-dismiss cooldown).
  - `NotificationFilter.kt` — Pure decision logic: `resolveBlink()` (allowlist + eco-mode debounce for initial arrival) and `resolveVisibleSegments()` (30-min `CONTINUOUS_SAFETY_CAP_MS` display filter).
  - `ActiveNotificationsStore.kt` — Cross-package `StateFlow<List<ActiveNotification>>` backed by JSON in `SharedPreferences` (`blinken_active_notifications`), plus `mergeReconciled()` and continuous nudge alarm scheduling.
  - `ActiveReminders.kt`, `FlashReminderReceiver.kt`, `ContinuousNudgeReceiver.kt` — Mutually exclusive self-terminating `AlarmManager.setAndAllowWhileIdle` (~60s inexact) loops: per-package reminders when unplugged vs. a single global nudge when charging.
  - `ChargingState.kt`, `DeviceLockState.kt`, `CallState.kt`, `DismissCooldown.kt`, `ListenerStatus.kt` — System state & permission helpers.
- `flash/` — Lockscreen display (`FlashActivity` is `singleTask`, `exported="false"`, `excludeFromRecents="true"`):
  - `FlashActivity.kt` — Branches live on `isDeviceCharging`: unplugged renders `FlashScreen` (brief centered badge + self-dismiss timer); charging renders `SnakeScreen` (keeps screen on, hides system bars). Handles touch (`dispatchTouchEvent` `ACTION_DOWN`) and back press via 30s `DismissCooldown`, plus a 250ms poll (`watchForUnlockTransition`) to finish on locked→unlocked transitions or live calls.
  - `FlashScreen.kt`, `SnakeScreen.kt`, `SnakeEngine.kt` — Compose visuals and pure boustrophedon ("lawnmower") sweep engine.
- `settings/` & `settings/ui/` — Persistence and UI:
  - `AllowlistRepository.kt`, `SettingsModel.kt`, `ColorPresets.kt`, `InstalledAppsProvider.kt` — Preferences DataStore serializing all `AppSettings` as a single `kotlinx.serialization` JSON string; app picker queries `MAIN`/`LAUNCHER` apps.
  - `SettingsScreen.kt`, `AddAppDialog.kt`, `AppEntryRow.kt`, `PermissionBanner.kt`, `InfoDialog.kt` — Material 3 Compose UI; loads installed apps off-main via `produceState` + `Dispatchers.IO`; rechecks special permissions on `ON_RESUME`.
- `ui/theme/` — Material 3 `Color.kt`, `Theme.kt`, `Type.kt`.
- `app/src/test/java/com/bammellab/blinken/` — JUnit 4 unit tests for pure logic (`NotificationFilterTest`, `ActiveNotificationsStoreTest`, `SnakeEngineTest`, `CallStateTest`, `DismissCooldownTest`, `AppSettingsSerializationTest`).

## 3. Conventions & Strict "Do Not" Rules

### Conventions
- **Stack:** Kotlin (`kotlin.code.style=official`), Jetpack Compose + Material 3, AndroidX Preferences DataStore, `kotlinx.serialization`, JUnit 4. Manage dependencies via `gradle/libs.versions.toml`.
- **Testable pure logic:** Keep filtering, reconciliation, cooldown, call-mode, serialization, and snake-stepping in pure functions with unit tests in `app/src/test/`.
- **Loaded vs. empty state:** Distinguish unloaded settings (`null`) from an empty allowlist (e.g., `SnakeScreen` seeds `collectAsState(initial = null)` and returns early until loaded; `BlinkenListenerService` falls back to a one-shot suspend read).
- **BuildConfig:** `buildFeatures.buildConfig = true` is enabled in `app/build.gradle.kts` so `InfoDialog` reads `BuildConfig.VERSION_NAME`.

### Strict "Do Not" Rules
- **Do not** call `startActivity()` directly from `BlinkenListenerService` — Android blocks background activity starts (BAL) silently; always trigger via `FlashTrigger`'s full-screen-intent notification.
- **Do not** bypass `FlashTrigger.flashSuppressedReason()` or record eco-mode debounce timestamps when a flash is suppressed.
- **Do not** remove or weaken `FlashActivity`'s touch/back dismissal (`dispatchTouchEvent` / `onBackPressedDispatcher`) or the 30s `DismissCooldown` — tightening re-triggers without a user escape hatch causes a lockscreen lockout.
- **Do not** remove `FlashActivity.onNewIntent()`, or forget to clear `FLAG_KEEP_SCREEN_ON` and restore system bars when the reused `singleTask` instance switches from continuous to legacy mode.
- **Do not** rename `FlashActivity.setSystemBarsHidden()` to `setImmersive()` — it would shadow `Activity.setImmersive()`.
- **Do not** remove `Build.VERSION.SDK_INT` branches for `minSdk 24` compatibility (e.g., lockscreen flags, 2-arg `onNotificationRemoved(sbn, rankingMap)` instead of the API 26+ 3-arg overload) or remove the `<queries>` manifest entry needed for `InstalledAppsProvider` on Android 11+.
- **Do not** replace `AudioManager.getMode()` with `TelephonyManager.getCallState()` (requires `READ_PHONE_STATE` on API 31+), replace `EXTRA_PLUGGED != 0` with `BatteryManager.isCharging()` (breaks docked/topped-off phones), or switch to exact alarms (`SCHEDULE_EXACT_ALARM`).
- **Do not** reuse per-app `AppEntry.durationMs` as the continuous-mode safety cap — keep `NotificationFilter.CONTINUOUS_SAFETY_CAP_MS` separate.
- **Do not** back up transient runtime SharedPreferences (`blinken_active_notifications.xml`, `blinken_eco_debounce.xml`, `blinken_dismiss_cooldown.xml` must stay excluded in `backup_rules.xml` and `data_extraction_rules.xml`), and do not skip refreshing `postedAtMs` in `ActiveNotificationsStore.add()`.
- **Do not** add a ViewModel layer, Navigation Compose (`NavHost`), or a foreground service without an explicit architectural decision.
- **Do not** leave `adb shell dumpsys battery unplug` set after testing — always run `adb shell dumpsys battery reset`.
