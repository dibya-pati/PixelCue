# PixelCue

![PixelCue Hero Banner](docs/images/pixelcue-hero.jpg)

A Material You Android bridge built in **Kotlin** and **Jetpack Compose** that connects **Google Pixel's ambient Now Playing** directly to **Amazon Music** (`com.amazon.mp3`) — with automatic background capture, lock-screen one-tap playback, a Quick Settings tile, Share Sheet &amp; multi-select history import, and a 3-tier Amazon Music playback engine. No root or custom ROM required.

---

## Why PixelCue Exists

Google Pixel's **Now Playing** automatically identifies music playing around you, but native one-tap streaming links are restricted to a hardcoded list of partners (such as YouTube Music, Spotify, and Apple Music) — **Amazon Music is not supported**.

1. **Closed Now Playing Ecosystem**: Pixel's Now Playing package (`com.google.android.apps.pixel.nowplaying`) hardcodes its `<queries>` streaming app allowlist and isolates its local recognition database inside Android's Private Compute Core, preventing third-party apps from adding themselves as native default players or reading the history database directly.
2. **Broken Generic Search Intents in Amazon Music**: Sending a standard Android `MEDIA_PLAY_FROM_SEARCH` activity intent directly to `com.amazon.mp3` fails silently — Amazon Music's `MusicHomeActivity` declares the intent filter in its manifest without implementing a query handler in its DEX bytecode, causing it to open the home screen and drop the song query.

**PixelCue solves both problems cleanly without root**: it listens locally via Android's `NotificationListenerService`, integrates with Pixel Now Playing History via Android's Share Sheet &amp; `WEB_SEARCH` intents, pre-resolves album artwork and Amazon ASINs, and drives real playback inside `com.amazon.mp3` through a resilient 3-tier playback engine.

---

## Screenshots & UI

![PixelCue Screens — App History, Lock Screen & Quick Tile, and Playback Engine](docs/images/pixelcue-screens.png)

1. **App & Captured History**: Material You companion dashboard showing live listener/Amazon Music status pills, a **Pixel History** shortcut, the **Latest Now Playing** hero card with artwork, an inline **Quick Play / Test Bridge** bar, search, Favorites filtering, and play-count tracking backed by local SQLite.
2. **Lock Screen & Quick Settings Tile**: Silent, zero-chime companion notification with album cover art and direct **`▶ Play Now`** / **`🔍 Search`** actions, paired with the **`PixelCue Play`** Quick Settings tile displaying the most recently detected song in its subtitle.
3. **Playback Engine & History Import**: Choose between **Instant Auto-Play** and **Amazon Music Search**, toggle notifications/artwork enrichment, configure deduplication cooldown (`1 min`–`30 min`), and play or bulk-import songs directly from Pixel's Now Playing History.

---

## How It Works (Once Now Playing Detects a Track)

![PixelCue End-to-End Architecture](docs/images/pixelcue-workflow.png)

1. **Ambient Detection (`NowPlayingListenerService`)**: Whenever Pixel Now Playing posts a recognition notification from `com.google.android.as` (Android System Intelligence), `com.google.intelligence.sense`, `com.google.android.apps.pixel.nowplaying`, or `com.kieronquinn.app.ambientmusicmod`, PixelCue filters out non-music channels (such as Live Caption, Smartspace, Clipboard, and database downloads) and parses the track metadata.
2. **Smart Parsing & Deduplication (`NowPlayingParser` & `TrackRepository`)**: Extracts song title and artist across single-line (`"Song by Artist"`, `"Song • Artist"`, `"Song — Artist"`), two-line, and multi-track share formats while stripping URLs, hashtags, and generic prompts. Repeated detections of the same song within your configured cooldown window (default: `5 min`) are deduplicated.
3. **Background Artwork & ASIN Pre-Caching (`MetadataEnricher` & `AmazonAsinResolver`)**: Looks up high-resolution album cover art and canonical metadata via Deezer Search (with iTunes Search fallback) and chains through `song.link` to extract and cache the Amazon Music `trackAsin` and `albumAsin` in SQLite.
4. **One-Tap Surfaces (`CompanionNotificationHelper` & `PlayLatestTileService`)**: Updates the **`PixelCue Play`** Quick Settings tile with the latest track and optionally posts a silent (`IMPORTANCE_LOW`) notification with **`▶ Play Now`** and **`🔍 Search`** buttons that launch the zero-UI `AmazonPlayTrampolineActivity`.
5. **3-Tier Amazon Music Playback Engine (`AmazonMusicLauncher`)**:
   - **Tier 1 — `MediaSession.playFromSearch`**: Uses `MediaSessionManager` (enabled by Notification Access) to locate `com.amazon.mp3`'s `MediaController` and invoke `transportControls.playFromSearch(query, extras)` with `MediaStore` audio focus, title, and artist extras. If Amazon Music is not yet running, PixelCue launches it and polls every `250 ms` (up to `6 s`) for its `MediaSession` to initialize, then fires `playFromSearch` automatically.
   - **Tier 2 — Exact Track ASIN Deep Link**: If `MediaSession` is unavailable, PixelCue resolves (or reads from cache) the track's Amazon ASIN and opens `https://music.amazon.com/tracks/<ASIN>?do=playfull` directly in `com.amazon.mp3`.
   - **Tier 3 — In-App / Web Search Fallback**: Falls back cleanly to `https://music.amazon.com/search/<query>` inside the Amazon Music app, or in your default browser if Amazon Music is not installed.

---

## Key Features

- **Automatic Background Capture**: Passively logs Pixel Now Playing identifications across Android 12–16+ (`API 31+`) without draining battery or requiring accessibility services.
- **Zero-UI Share Sheet & Search Bridge**: Tap **Share → Play on Amazon Music** (or **Search → Play on Amazon Music**) from Pixel's Now Playing History for instant playback with zero intermediate screens.
- **Multi-Select History Bulk Import**: Long-press multiple past songs in Pixel Now Playing History and share them to **Play on Amazon Music** to import your backlog with artwork and Amazon ASINs.
- **Quick Settings Tile (`PixelCue Play`)**: Displays the latest identified song in the tile subtitle and launches playback in one tap from anywhere.
- **Material You Companion App**: Full local SQLite track history, Favorites tab, instant search, play counters, Quick Play test bar, and plain-text history export.
- **Dual Playback Modes**: Switch between **Instant Auto-Play** (3-tier engine) and **Amazon Music Search** at any time.

---

## How to Build from Source

### Prerequisites
- **JDK 17** (`JAVA_HOME` pointing to OpenJDK 17 or Android Studio's embedded JBR)
- **Android SDK Platform 34** (`ANDROID_HOME` configured, or `sdk.dir` set in an untracked `local.properties`)
- **Android Studio Jellyfish+** (for GUI builds) or **Git + Gradle Wrapper** (for CLI builds)

### Option A — Android Studio
1. Clone the repository:
   ```bash
   git clone https://github.com/dibya-pati/PixelCue.git
   ```
2. Open the `PixelCue` folder in **Android Studio**.
3. Wait for **Gradle Sync** to finish.
4. Connect your Google Pixel (USB or Wireless Debugging) and click **Run (`app`)**.

### Option B — Command Line (macOS / Linux / Windows)
1. Clone and build the project + run unit tests:
   ```bash
   git clone https://github.com/dibya-pati/PixelCue.git
   cd PixelCue
   ./gradlew testDebugUnitTest assembleDebug
   ```
   *(On Windows PowerShell/CMD, run `.\gradlew.bat testDebugUnitTest assembleDebug`.)*

2. The compiled APK is output to:
   ```text
   app/build/outputs/apk/debug/app-debug.apk
   ```

3. Install onto your Pixel over **USB ADB** or **Wireless ADB**:
   - **USB ADB**:
     ```bash
     adb install -r app/build/outputs/apk/debug/app-debug.apk
     ```
   - **Wireless ADB** (Android 11+ *Developer options → Wireless debugging*):
     ```bash
     adb pair <ip>:<port> <code>
     adb connect <ip>:<port>
     adb install -r app/build/outputs/apk/debug/app-debug.apk
     ```

---

## How to Use on Google Pixel

![How to Use PixelCue](docs/images/how-to-use-guide.png)

### Quick Reference Table

| What You Want to Do | Where to Tap | What PixelCue Does |
| :--- | :--- | :--- |
| **Play a newly detected song** | **`▶ Play Now`** on notification *(or **Play on Amazon** in-app)* | Starts instant playback on Amazon Music *(or **`🔍 Search`** for results)* |
| **Play the latest song from anywhere** | **`PixelCue Play`** Quick Settings tile | Launches playback for the most recent track in one tap |
| **Play 1 past song from Pixel History** | **`↺ Pixel History`** → tap song → **Share → Play on Amazon Music** *(or Search icon)* | Plays immediately in Amazon Music with zero intermediate screens |
| **Bulk-import Pixel History backlog** | **`↺ Pixel History`** → long-press songs → **Share → Play on Amazon Music** | Imports selected tracks into PixelCue and fetches art & ASINs |
| **Test or play any track manually** | **Test or play any track...** bar inside **PixelCue** → **Play** | Runs the 3-tier Amazon Music playback engine right away |

---

### Step 1: 60-Second First-Time Setup

1. Ensure **Amazon Music** (`com.amazon.mp3`) is installed and signed in on your Pixel.
2. Ensure your Pixel's built-in **Now Playing** is enabled (*Settings → Sound & vibration → Now Playing → Identify songs playing nearby*).
3. Open **PixelCue** → tap **Enable Notification Access** → toggle **PixelCue** **ON** (this unlocks both background Now Playing detection and direct `MediaSession` voice auto-play into Amazon Music).
4. *(Recommended, Android 13+)* Tap **Allow Instant Play Notifications** inside PixelCue so a silent **`▶ Play Now`** button appears whenever a track is recognized.
5. *(Optional)* Swipe down twice to open full Quick Settings → tap the **Edit (pencil)** icon → drag **`PixelCue Play`** into your active tiles.

> [!TIP]
> **Android 13–16 Restricted Settings**: If you sideloaded the APK via a browser or Files instead of `adb install`, Android disables Notification Access by default. Open **Settings → Apps → PixelCue → `⋮` (top right) → Allow restricted settings**, then return to PixelCue to toggle Notification Access **ON**.

### Step 2: Workflow A — Playing Newly Detected Songs Around You (Automatic)

Whenever music plays nearby and your Pixel identifies it, PixelCue silently captures the track in the background, fetches album artwork & Amazon ASINs, and updates your one-tap playback surfaces with zero popups:

- **Lock Screen / Notification Shade**: Tap **`▶ Play Now`** on the silent PixelCue notification to start playing immediately (or tap **`🔍 Search`** to jump straight to search results).
- **`PixelCue Play` Quick Settings Tile**: Pull down Quick Settings from anywhere and tap **`PixelCue Play`** (the tile subtitle always displays the latest recognized track).
- **Inside the `PixelCue` App**: Tap **Play on Amazon** on the **Latest Now Playing** hero card or the play button on any track in **Recent Detections**.

### Step 3: Workflow B — Playing or Bulk-Importing Existing Songs from Pixel's Now Playing History

1. Open your Pixel's native history by tapping the **`↺ Pixel History`** chip inside PixelCue *(or via **Settings → Sound & vibration → Now Playing → Now Playing history**)*.
2. **Play 1 past song immediately**: Tap any song → **Share → Play on Amazon Music** *(or tap the Search magnifying-glass icon on a track and select **Play on Amazon Music**)* — plays immediately in Amazon Music with zero intermediate screens.
3. **Bulk-import your backlog**: Long-press songs in Pixel Now Playing History to multi-select as many tracks as you like → **Share → Play on Amazon Music** — imports every selected track into PixelCue and automatically fetches album art and Amazon ASINs in the background.

### Step 4: Testing Instantly & Customizing Playback

- **Test right away (no ambient music needed)**: Type any song (e.g., `Midnight City by M83` or `midnight city m83`) into the **Test or play any track...** bar in PixelCue and tap **Play**.
- **Playback Modes & Cooldown**: Tap the **Settings (`⚙`)** icon in the top bar to switch between **Instant Auto-Play** (direct `MediaSession` voice playback + cached ASIN `?do=playfull` deep link) and **Amazon Music Search** (opens matching track search results inside Amazon Music), toggle **Instant "Play Now" Notification**, **Auto-dismiss on Play**, and **Auto-fetch Album Artwork**, or adjust the deduplication cooldown (**`1m`**, **`5m`**, **`15m`**, **`30m`**).

### Troubleshooting

- **Notification Access toggle is greyed out ("Restricted setting")**: Open **Settings → Apps → PixelCue → `⋮` → Allow restricted settings**, then re-open Notification Access and toggle **PixelCue** **ON**.
- **Pixel shows songs on lock screen, but PixelCue doesn't log them**: Check **Settings → Apps → See all apps → Android System Intelligence → Notifications** and ensure **Recognized Music Notifications** is enabled.
- **Amazon Music opens to home screen briefly when cold-started**: Normal on cold launch — PixelCue automatically polls up to 6 seconds for Amazon Music's `MediaSession` to initialize and begins playback as soon as startup completes.

---

## Project Structure

```text
app/src/main/java/com/pixelcue/app/
├── amazon/
│   ├── AmazonAsinResolver.kt          # Deezer/iTunes seed lookup + song.link HTML ASIN extractor & LRU cache
│   └── AmazonMusicLauncher.kt         # 3-tier playback engine (MediaSession, ASIN deep link, search/web)
├── data/
│   ├── MetadataEnricher.kt            # Cover art bitmap loader & metadata enrichment coordinator
│   ├── PreferencesManager.kt          # SharedPreferences-backed reactive AppSettings store
│   ├── TrackDatabaseHelper.kt         # Local SQLite schema (tracks, ASINs, favorites, play counts)
│   └── TrackRepository.kt             # Deduplication, metadata/ASIN enrichment, StateFlow repository
├── model/
│   ├── AppSettings.kt                 # Playback mode, notification, artwork & cooldown settings
│   ├── IdentifiedTrack.kt             # Track entity model
│   └── PlaybackMode.kt                # AUTO_PLAY and IN_APP_SEARCH modes
├── parser/
│   └── NowPlayingParser.kt            # Channel filtering, single/multi-track parsing & noise rejection
├── service/
│   ├── CompanionNotificationHelper.kt # Silent IMPORTANCE_LOW notification with Play/Search actions
│   ├── NowPlayingListenerService.kt   # NotificationListenerService for Pixel Now Playing providers
│   └── PlayLatestTileService.kt       # Quick Settings tile displaying & launching the latest track
└── ui/
    ├── AmazonPlayTrampolineActivity.kt # Zero-UI trampoline for Share, Web Search, Media Search, Tile & Alerts
    ├── MainActivity.kt                # Edge-to-edge Material 3 host activity
    ├── MainViewModel.kt               # UI state, filtering, quick play & history export
    ├── components/
    │   └── ArtworkThumbnail.kt        # Async album artwork loader with placeholder fallback
    ├── screens/
    │   └── PixelCueScreen.kt          # Companion app UI, hero card, Quick Play, history & settings sheet
    └── theme/
        └── Theme.kt                   # Material You dynamic color & Amazon cyan accent tokens
```

---

## Privacy & Permissions

PixelCue is designed to be completely private — **all track history, play counts, and preferences stay 100% local in on-device SQLite**. There are zero analytics, zero crash telemetry SDKs, and zero user accounts.

- **`BIND_NOTIFICATION_LISTENER_SERVICE`** (`NowPlayingListenerService`): Used solely to detect track identification notifications from Pixel Now Playing packages (`com.google.android.as`, `com.google.intelligence.sense`, `com.google.android.apps.pixel.nowplaying`, `com.kieronquinn.app.ambientmusicmod`). Notifications from all other apps and non-music system channels are ignored immediately in memory.
- **`POST_NOTIFICATIONS`** *(optional)*: Used only to display the silent **`▶ Play Now`** / **`🔍 Search`** companion notification when a new song is detected.
- **`INTERNET`**: Used solely when **Auto-fetch Album Artwork** or **Instant Auto-Play** ASIN resolution is active to query public track metadata from Deezer/iTunes and resolve Amazon Music ASINs via `song.link`.

---

## License

Released under the [MIT License](LICENSE).
