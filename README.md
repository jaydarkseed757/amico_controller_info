# Amico Controller — APK Analysis

> Static analysis of `AmicoController_10.12.12.apk` (no execution / no network capture).
> Generated 2026-06-24.

## 1. Summary

**Amico Controller** is the official smartphone app for the **Intellivision Amico** retro game console. It turns an Android phone (or Android TV device) into a touchscreen game controller for the console, communicating with the console ("server") over the local network. The phone renders a software controller — a touch disc, action buttons, keypad, dice shaker, etc. — whose skin and on-screen layout are pushed down from the game currently running on the console.

It is a **Unity 2022 / IL2CPP** application built on Intellivision's proprietary **"Spark Ace"** UI engine. The C# game code is fully retained as readable namespaces/class names in the IL2CPP metadata, which is what most of this report is reconstructed from.

| | |
|---|---|
| **Package** | `com.intellivision.AmicoController` |
| **App label** | Amico Controller |
| **Version name** | `10.12.12` |
| **Version code** | `14` |
| **APK size** | ~54 MB (uncompressed/stored entries) |
| **Signed by** | `O=Intellivision` (self-signed) |
| **Cert algorithm** | SHA1withRSA, 2048-bit RSA |
| **Cert validity** | 2021-06-04 → 2071-05-23 (50-year cert) |
| **Engine** | Unity `2022.3.62f3`, IL2CPP, Release, StripEngineCode |
| **Native ABIs** | `arm64-v8a`, `armeabi-v7a` |

## 2. Android Manifest

### Main component
- Single activity: `com.unity3d.player.UnityPlayerActivity` (standard Unity entry point).
- Intent filters: `MAIN` + `LAUNCHER` **and** `LEANBACK_LAUNCHER` → ships as both a **phone app and an Android TV app**.

### Permissions
| Permission | Likely purpose |
|---|---|
| `INTERNET` | Network/socket comms with the console; Unity Services/analytics |
| `BLUETOOTH` | Bluetooth (legacy) — controller/peripheral support |
| `RECORD_AUDIO` | Microphone — used by `MicrophoneRecorder` / `PitchDetector` (blow/voice game input) |
| `MODIFY_AUDIO_SETTINGS` | Audio routing for native audio engine |
| `VIBRATE` | Haptic feedback on the controller |

### Declared hardware features
- `android.hardware.microphone`
- `android.hardware.sensor.accelerometer` (motion / tilt control)
- `android.hardware.touchscreen`, `…multitouch`, `…multitouch.distinct`
- `uses-feature glEsVersion` (OpenGL ES 3.x)

### Unity meta-data flags
`unity.splash-enable`, `unity.splash-mode`, `unity.launch-fullscreen`, `unity.render-outside-safearea`, `unity.auto-report-fully-drawn`. Boot config sets `androidStartInFullscreen=1`, `androidRenderOutsideSafeArea=0`.

## 3. Native libraries (`lib/arm64-v8a`)

| Library | Size (arm64) | Role |
|---|---|---|
| `libil2cpp.so` | ~37 MB | All C# game logic compiled to native (IL2CPP) |
| `libunity.so` | ~16 MB | Unity engine runtime (built with clang 12) |
| `libSparkAceUnity.so` | ~3.7 MB | **Intellivision "Spark Ace" engine** native bridge |
| `libnativeaudioe7.so` | ~108 KB | **Exceed7 "Native Audio"** plugin (low-latency Android audio; Ogg/Vorbis) |
| `libmain.so` | ~7 KB | Unity `NativeLoader` bootstrap |

Both `arm64-v8a` and `armeabi-v7a` are shipped.

## 4. Application architecture (reconstructed from IL2CPP metadata)

All app code lives under two namespaces: **`InTv.Amico`** (app logic) and **`InTv.Utils`** (framework/utilities). `InTv` = Intellivision. Source paths confirm a Unity project layout (`\Assets\Scripts\…`).

### 4.1 Core system — `AmicoControllerSys` (a state machine)
The whole app is driven by a large explicit state machine (`InTv.Utils.StateMachine` / `StateBehaviour`). Notable states reveal the full UX flow:

- **Startup/connection:** `StateSplash`, `StateSearching`, `StateSelectServer`, `StateConnectingToServer`, `StateHCID`, `StateReady`
- **Accounts/sign-in:** `StateSignIn`, `StateSignInRouting`, `StateCreateAccount`, `StateEditAccount`, `StateConfirmPassword`, `StatePasswordCheck`, `StateAccountInUse`, `StateAccountMissing`, `StateNoNickname`, `StateVerifyInfo`, `StateGuestSignIn`, `StateGuestAutoSignInWelcome`, `StatePlayerAutoSignInWelcome`, `StateWelcome`
- **In-game:** `StateInitingGameAssets`, `StateGameSplash`, `StateGameOptions`, `StateGameGoodbye`, `StateDiceSharker` (dice roll), `StateHomeMenu`
- **Safety/onboarding gates:** `StateLanyardLiability`, `StateNoLanyard`, `StateMotionControlWarning`, `StateLanguageSelect`
- **Power/lifecycle:** `StatePaused`, `StateSleeping`, `StateSuspended`, `StateAmicoRestarting`, `StateAmicoShuttingOff`, `StatePersistentAppTravel`, `StateSuspendedAppTravel`

### 4.2 Pause / settings menus — `AmicoHomePause`
A nested menu state machine (the in-app "home/pause" overlay):
`StateHomeMenu`, `StateGameMenu`, `PreferencesMenu`, `EffectsMenu`, `ConsoleMenu`, `ControllerSkinMenu`/`ControllerSkinSubMenu`, `StateControlsMenu`, `StateDiscInputMenu`, `StateTouchscreenMenu`, `StateTouchLocMenu`, `StateIndicatorsMenu`, `StateButtonEditMenu`, `StateBrightness`, `StateAudioVolume` (separate `GameAudioVolume` / `ControllerAudioVolume`), `StateLanguageSelect`, `StateServerIPMenu`, `StateConsoleLog`, `StateDebugMenu`, `StatePerfMenu`. Includes a manual **Server IP** entry screen and a developer/debug/perf menu.

### 4.3 On-screen controls (`\Assets\Scripts\Controls\…`)
- `AmicoDisc` / `DiscRotate` — the Amico's signature circular touch **disc**
- `AmicoTouchpad`, `AmicoButton`, `AmicoToggleButton`, `AmicoHomeButton`
- `ActionButtonOrienter` — repositions action buttons (portrait/landscape, left/right-handed)
- `DiceShaker`, `Crawler`, `ColorSeeSaw`, `CameraRig` — game-specific mini-controllers
- `GestureHandling` — `Gesture`, `Drag`, `Rotate`, `Zoom`
- `TSKeyboard` (on-screen keyboard, `KeyboardMode`), `TSListScroll`/`TSListItem`/`PageScroller` (scrollable lists)
- `MicrophoneRecorder` + `PitchDetector` — mic-based input (blow/pitch games)

### 4.4 Spark Ace UI engine (`\Assets\Scripts\SparkAce\…`)
`Ace`, `AceEventInfo`, `SparkAce`, `SparkAceTouch`, `RollMapScroller`. The `.ace` files in `assets/` (`AmicoConnect.ace`, `AmicoSplash.ace`, `keypad.ace`, `dice.ace`, `sysDialog.ace`, `sysPower.ace`, etc.) are Spark Ace scene/widget descriptions. Games push their own Ace UI to the controller at runtime (`AceOpenPop[...]` log strings show server-driven popups).

### 4.5 Networking & protocol (`InTv.Utils` + `InTv.Amico`)
This is a **custom Wi-Fi LAN protocol**, not Bluetooth, for the console link:

- **Discovery:** UDP broadcast. Strings: `ClientBroadcast`, `CheckForBroadcast`, `Received Server BroadcastResponse from: {0} - '{1}', caps={2}`, `HandleServerBroadcastResponse`. The app broadcasts and listens for consoles ("servers") on the LAN, then offers a server-selection list (`ServerBrowserInfo`).
- **Connection:** `ConnectionClientController`, `PlayerCommsClient`/`PlayerCommsShared` (`HostInfo`, `ConnectionInfo`, `ConnectionIntentData`). Logs: `Connecting to server: {0}, serverCaps={1}`, `Starting Up Network Communication for CLIENT`, version handshake `amicoApiVersion: {0}.{1}.{2}`.
- **Reliable transport over UDP:** `ReliComm` (`Sender`, `Receiver`, `Data`, `ICommConnection`), `ReliCommSenderClient`, `FilteredCommConnection`. Custom packet framing with an **Internet-checksum** integrity check (`Corrupted packet ignored. Internet Checksum failed`, `numBadUdpPackets`, `BlobBytesPerPacketWiFi`). Also references Unity's `Unity.Networking.Transport`.
- **Serialization:** `XferCodec` (`Reader`/`Writer`), `PacketEventXferProtocol` with ring/queue buffers (`ByteRingBufferPowerOf2`, `ByteBufferQueue`), `CompressedQuaternion` (compact motion-data transfer).
- **Input upstream:** `ControllerInputSender` / `ControllerInputXferData` — sends touch/disc/button/motion input to the console.
- **Asset downstream:** `BlobXfer` (`SendXferData`/`ReceiveXferData`/`XferData`), `ControllerAssetsClient` (`ControllerAsset`), `ProgressBarAssetDownload`, `NetworkEventXferClient`/`Shared`, `RemoteEvent`/`BlobSource`. The console streams per-game controller skins/assets to the phone (the "Downloading assets…" UI), cached by directory-blob hash.

### 4.6 Player accounts & security
- `AmicoPlayerAccountsClient` (`AccountCreationRequest`, `AccountListRequest`), `AmicoPlayerAccountsShared` (`PlayerAccountCache`).
- **`InTv.Utils.BCrypt`** — bcrypt password hashing on the client (sign-in / account creation with password confirm).

### 4.7 Utilities (`InTv.Utils`)
`StateMachine`/`StateMachineBehaviour`, `Tween`/`TweenFloat`/`TweenVector2`/`TweenVector3` (animation), `AudioFx`, `ScreenInput`/`TouchData`/`TrackedTouchData`, `CondLog`/`LogChannel`/`CondLogControl` (channelized conditional logging — there's a `CloudLogging`/remote-logging toggle, disabled in this build), `JsonLocProvider`/`Localized`/`IntTexts` (localization), `CfgCsv`, `FpsCalc`/`FpsUITextSetter`/`TicksCalc` (perf), `GUIDs`, `BCrypt`.

## 5. Assets

### Localization (8 languages, region variants)
JSON string tables: `EN`, `EN-GB`, `FR`, `FR-CA`, `ES-ES`, `ES-MX`, `DE`, `DE-DE`, `IT`, `NL`, `PL-PL`, `PT-BR`. Keys cover onboarding, menus, account flows, etc. (e.g. `WP_HELLO`, `MENU_CONNECTING`, `MENU_PLAY_AS`). Loaded via `JsonLocProvider`.

### Controller skins (`assets/Skins/`)
Cosmetic controller faceplates pushed/selectable in the skin menu: `GraphiteBlack`, `GlacierWhite`, `GalaxyPurple`, `GTORed`, plus novelty skins — `Pizza_Base` (`pepperoni.png`, `pepperoni`), `GrilledBurger`, `GotMilkCookie`, `GrandpasBrown(Plastic)`. Shared materials: `metal.png`, `plastic.png`, rubber-button states, LED/frame art, `skins.json` manifest.

### System / dialog UI (`assets/`, `assets/Dialogs/`)
Splash (`AmicoSplash.ace/.png/.ogg`), connect screen (`AmicoConnect.ace`), keypad (`keypad.ace`, `keypad_v2.ace`, `portraitKeys.bin`/`landscapeKeys.bin`), dice (`dice.ace/.png`, `diceBox.png`), cradle art, battery toasts/atlases (`batChargeToast`, `batCriticalToast`, `batStateToast` — shows phone battery state to the console), power/pause/ready system dialogs, language flag icons, gear/back/quit/trash/check/rotate-lock icons. Bitmap fonts: `FuturaPT-Demi`, `FreeMonoBold`, `Keycapsymbols`, `sysfont`, etc. Seasonal art present (`Holiday2021.png`, `SnowTile_*`).

## 6. Third-party / Unity components

From `ScriptingAssemblies.json`:
- **Unity Services / Analytics:** `Unity.Services.Core.*`, `Unity.Services.Analytics`, `Unity.Analytics.DataPrivacy`, `UnityEngine.UnityAnalytics*`, `UnityEngine.PerformanceReportingModule`, `UnityEngine.CrashReportingModule`. (`UnityServicesProjectConfiguration.json` present; a Unity Cloud project GUID is embedded.)
- **Newtonsoft.Json** (`Newtonsoft.Json.dll`).
- **TextMeshPro** (`Unity.TextMeshPro`).
- **Unity UI**, **AI Navigation**, **Timeline**.
- **E7.NativeAudio** (Exceed7 Native Audio) for low-latency audio.
- Custom: `Assembly-CSharp.dll`, `Assembly-CSharp-firstpass.dll`.

Identifiers: Unity build GUID `d1df39ce48404695ab9b215d431c0d98`; app GUID `198f6640-3e21-4968-a04b-36903dce5697`.

## 7. Privacy / security observations

- **No dangerous runtime permissions beyond mic** — the app is LAN-scoped. It does not request location, contacts, storage, or camera.
- **Microphone (`RECORD_AUDIO`)** is genuinely used for gameplay (pitch/blow detection), not just routing.
- **Passwords are bcrypt-hashed client-side** (`InTv.Utils.BCrypt`) before account operations — good practice.
- **Custom UDP protocol with checksums** but no obvious evidence of transport encryption (TLS) for the console link in the retained strings — expected for a same-LAN console pairing, but worth noting it is **not end-to-end encrypted** and trusts the local network.
- **Analytics/telemetry:** Unity Analytics, Performance Reporting, and Crash Reporting modules are bundled (subject to Unity's data-privacy consent flow). A remote/cloud-logging hook exists in code but is disabled in this build.
- **Self-signed Intellivision certificate**, valid through 2071. SHA1withRSA is a legacy signature digest (acceptable here as it's only the v1 JAR signature; APK Signing Scheme v2/v3 metadata also present via `app-metadata.properties`).
- **Code is not obfuscated** — full C# class/namespace/source-path names are recoverable from IL2CPP metadata, making the app easy to reverse-engineer.

## 8. How it works (one-paragraph mental model)

On launch the phone shows a splash, then **UDP-broadcasts** on the local Wi-Fi to discover Amico consoles, presents a server list (or a manual IP entry), and connects over a **custom reliable-UDP protocol** with a version handshake. The user signs in to a player account (bcrypt-protected) or plays as guest, passing safety gates (lanyard/motion warnings). When a game starts, the console **streams controller assets/skins** (blob transfer) and **Spark Ace UI layouts** down to the phone, which renders the appropriate controls (disc, buttons, keypad, dice, mic, motion). The phone then **streams the user's touch/motion input back** to the console in real time, while showing battery/connection status and an in-app pause/settings menu.
