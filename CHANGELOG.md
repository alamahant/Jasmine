# Changelog

## [2026-12-26] - Release v1.3.6

### Changed
- **Maintenance**
  - Updated yt-dlp and quickjs to their latest versions

## [v1.3.5] - 2026-11-11

### Fixes

**YouTube Extraction**
- Updated bundled yt-dlp to 2026.08.19
- Added quickjs-ng so yt-dlp can solve YouTube's JavaScript challenges
- YouTube links now extract and play reliably again

### Changed

**Build**
- Flatpak manifest now ships yt-dlp and quickjs-ng together

---

## [v1.3.4] - 2026-09-16

### Fixes

**YouTube Extraction**
- Fixed YouTube stream extraction broken by recent YouTube changes
- Switched YouTube to the web_embedded player client
- YouTube URLs now return a single merged MP4 stream instead of separate video and audio tracks
- Added dedicated YouTube extraction path; other streaming sites unchanged
- Restored playback of YouTube links in the player

### New Features

**Info Buttons**
- Added info button to the IPTV search dialog with a quick guide tooltip
- Added info button to the radio stations search dialog with a quick guide tooltip
- Added info button to the podcast search dialog with a quick guide tooltip

---

## [v1.3.3] - 2026-07-02

### New Features

**Bookmark Manager**
- Full CRUD operations with folder support (Default, Favorites, Reading List + custom)
- Duplicate detection with highlighting
- Multi-select delete
- Persistent notes/comments per bookmark
- Dark theme support

**History Manager**
- Automatic browsing history tracking with date filtering
- URL normalization (no duplicates)
- Multi-select delete
- Search by title/URL

**Search/Find**
- Dashboard: search cards (websites, sessions, radio, IPTV, podcasts)
- WebView: find text in page (case insensitive, real-time)

**YouTube/SPA Navigation Fix**
- History now records YouTube internal navigation (SPA)
- 1.5s delay ensures title is loaded

**UI/UX Improvements**
- Dark theme support for all dialogs
- Window hides on close (reopen via menu)
- History/Bookmarks enable/disable toggle with QSettings persistence
- Sandwich menu with quick access to all features

---

## [v1.3.2] - 2026-05-24

### New Features: Xtream Codes API Support

**IPTV Tab:**
- Added Xtream Codes API support for IPTV providers
- Connect using Server URL, Username, and Password
- Optional User-Agent header for providers that require it
- Automatic channel loading from Xtream server
- Same channel selection and preview functionality as M3U playlists

---

## [v1.3.1] - 2026-05-22

### Fixed
- Removed separator lines appearing above podcast episode items.

---

## [v1.3.0] - 2026-05-22

### New Features: Podcast Manager

**Podcast Tab:**
- Complete podcast manager with grid-based cards for subscribed shows
- Browse podcasts via iTunes Search API (search by name, category, or author)
- Subscribe directly using RSS feed URL (works with any podcast host)
- Import/Export podcast subscriptions using OPML format (standard for podcast apps)
- Automatic episode fetching and parsing from RSS feeds
- Download and cache podcast artwork locally
- Episode list with play/stop controls, duration, and publish date
- Purple bold highlight for currently playing episode
- Manual icon generation for podcasts without artwork
- Play episodes using existing AdFreePlayerDialog

**Podcast Details Panel:**
- Show artwork, title, author, category, feed URL, website link
- Episode count and last updated timestamp
- Collapsible comments section with auto-save
- Refresh individual podcast feed
- Unsubscribe button

**Podcast Card:**
- 200x200 square card with artwork, title, author, episode count
- Unsubscribe button on card
- Purple playing indicator when any episode is playing

**Podcast Search Dialog:**
- Search by name, category, or author via iTunes API
- Subscribe by direct RSS feed URL
- Results table with podcast, category, author
- Preview section with details before subscribing
- Non-modal dialog (stays open for multiple subscriptions)

**Import/Export:**
- Export podcast subscriptions to OPML file for backup or migration
- Import subscriptions from OPML file
- Duplicate detection prevents double subscriptions

**Technical Improvements:**
- RSS feed parser using QXmlStreamReader
- Background episode fetching doesn't block UI
- Automatic artwork download and caching
- Persistent storage using QDataStream
- Dark theme support for all podcast dialogs

### Radio & IPTV Enhancements:
- Added "Refresh All Podcasts" action in Tools menu
- Fixed episode highlight persistence when switching tabs
- Added generate icon button with warning message for podcasts
- Improved list widget styling for dark theme

### Bug Fixes:
- Fixed episode highlight disappearing when switching podcasts
- Fixed artwork not displaying for imported podcasts
- Fixed URL subscription parsing for various feed formats
- Fixed duplicate detection in OPML import

---

**Full changelog:** [v1.2.9] - [v1.3.0]

## [v1.2.9] - 2026-05-21

### New Features: Radio Stations & IPTV

**Radio Stations Tab:**
- Complete radio station manager with grid-based cards (200x200)
- Manual add via detail panel (Name, URL, Country, Genre, Bitrate, Codec, Comments)
- Browse/search via Radio Browser API (name, country, or browse all)
- Local filtering of search results
- Download and cache station icons locally
- Save/load stations using QDataStream
- Play/Stop using existing AdFreePlayerDialog
- Purple border playing indicator
- System tray notification on playback start
- Non-modal browse dialog for batch adding

**IPTV Tab:**
- Complete IPTV channel manager following same pattern as Radio
- Add channels manually or import M3U playlists (remote URL or local file)
- Background parsing with QFuture (handles 10,000+ channels without UI freeze)
- Select channels via checkboxes, add multiple at once
- Optional preview playback before adding
- Automatic icon download on channel selection
- Manual icon generation via random SVG generator
- Category-based organization (from group-title)

**Both Radio & IPTV Share:**
- 3-column grid layout with square cards
- Play/Stop/Delete buttons on each card
- Detail panel with editable fields
- Search cards across all tabs via magnifying glass button
- Persistent storage with automatic save/load
- Dark theme support

**AdFreePlayerDialog Improvements:**
- Added `mediaStopped`, `mediaLoaded`, `mediaFailed`, `dialogClosed` signals
- URL display now uses QLineEdit (scrollable, selectable)
- Close event properly hides dialog without deleting

**Radio Browser API:**
- Server discovery via DNS lookup, cached in QSettings
- Manual refresh option in Tools menu

**M3U Parser:**
- Parses channel name, logo URL, category, resolution
- Remote URL and local file support

**UI Enhancements:**
- Search magnifying glass in toolbar
- Empty state messages for tabs
- Dark theme styling for all dialogs

**Bug Fixes:**
- Fixed player button state sync
- Fixed memory cleanup
- Added duplicate detection
- Fixed card selection highlighting

---

### [v1.2.8] - 2026-05-17

**Added yt-dlp to Flatpak manifest:**
- yt-dlp now bundled directly in the Flatpak package
- No manual installation required for Flatpak users
- Module downloads yt-dlp binary from official GitHub releases
- Installed to `/app/bin/yt-dlp` with executable permissions
- Works out of the box with no external dependencies

**Flatpak manifest changes:**
```yaml
- name: yt-dlp
  buildsystem: simple
  build-commands:
    - install -D yt-dlp /app/bin/yt-dlp
    - chmod +x /app/bin/yt-dlp
  sources:
    - type: file
      url: https://github.com/yt-dlp/yt-dlp/releases/download/2026.03.17/yt-dlp_linux


--- 

## [v1.2.7] - 2026-05-16

### New Feature: Ad-Free Video Player

**Why this matters:** The built-in ad blocker cannot block YouTube ads, and QWebEngine doesn't support extensions like AdBlock Plus. This feature provides an excellent way to watch YouTube, Vimeo, Dailymotion, Rumble, and Odysee without any video ads.

**How it works:**
- Uses yt-dlp backend to extract direct stream URLs, bypassing ad injection points
- Native QMediaPlayer rendering with hardware acceleration
- Full video controls: play/pause, volume, progress slider, fullscreen, aspect ratio options
- One-click "Stream" button in toolbar loads current page URL into player
- Right-click context menu for quick access to all controls
- Auto-hide interface on click for maximized viewing
- Player state persisted across sessions via QSettings

**Technical improvements:**
- Proper process cleanup prevents orphaned yt-dlp processes
- Volume level remembered when muting/unmuting
- Graceful timeout handling for stream extraction

---

## [v1.2.6] - 2026-03-08

### New Features

- **Essential Buttons Highlighting**: Added "Highlight Essential Buttons" option in View menu. When enabled, the Dashboard/WebView switcher, Save Session, and Open Selected Website buttons are highlighted with distinct background colors, making core functionality more visible and intuitive for new users. State is persisted across sessions via QSettings.

- **Simplified Storage Paths**: Downloads and screenshots are now saved directly to `~/Documents/Jasmine/Downloads` and `~/Documents/Jasmine/Screenshots` respectively, eliminating deep OSTree nesting and making files easily accessible to users.

### Improvements

- **Profile-Aware Link Handling**: Fixed new tab/window behavior to consistently respect profile selection. Links opened via right-click "Open in new tab" now correctly preserve the calling tab's profile (shared, private, or named), while links that open by left-clicking use the universal shared profile.

- **Centralized Constants Management**: Implemented a dedicated constants file (`Constants.h/cpp`) to manage all application paths and shared variables across classes, ensuring consistency and maintainability.

### Bug Fixes

- **Debugged Duplicate Tabs**: Resolved issue where Gmail --and others-- sign-in links would open two identical tabs. Popup windows are now handled with a dedicated `newPopupRequested` signal and proper profile propagation, eliminating duplicates while preserving profile context.

---

## [v1.2.5] - 2026-03-05

### New Features

- **NVIDIA GPU Workaround**: Added "Disable GPU Acceleration" option in Tools menu for users experiencing graphical issues. When enabled, this setting applies the `--disable-gpu` flag to QtWebEngine, resolving crashes and rendering problems on NVIDIA systems. A restart notification ensures users understand when changes take effect.

### Dependency Updates

- **Flatpak Runtime**: Updated base application to `io.qt.qtwebengine.BaseApp` version 6.10
- **KDE Platform**: Updated runtime to `org.kde.Platform` version 6.10

---

## [v1.2.4] - 2025-12-21

### Enhancements

- **Card Size Optimization**: Increased website and session card dimensions from 180×180 to 200×200 pixels, providing more space for title text and improving readability.

- **UI Visibility Improvements**: Enhanced splitter handle visibility by increasing width and adding distinct styling, making the draggable divider more apparent and user-friendly.

### Code Improvements

- Performed minor code polishes and improvements.

---

## [v1.2.3] - 2025-12-13

### Updated Dependencies

- **Runtime Update**: Updated the base runtime from org.kde.Platform version '6.8' to version '6.9'. This transition was necessary because version 6.8 has reached its End-of-Life (EOL).

- **Base App Update**: Updated the base application from io.qt.qtwebengine.BaseApp version '6.8' to version '6.9' to maintain compatibility with the new platform runtime.

---

## [v1.2.2] - 2025-10-31

### Bug Fixes and Improvements

- **Custom Context Menu Implementation**: Subclassed QWebEnginePage and created a fully functional custom context menu with enhanced functionality and improved user experience.

- **Consistent Profile Linking**: Ensured links opened from a tab share the same profile type as the calling tab, maintaining profile consistency across navigation and new tab operations.

- **Code Polishes and Improvements**: Performed various code optimizations, refactoring, and maintenance improvements for better performance, stability, and maintainability.

---

## [v1.2.1] - 2025-07-23

### Bug Fixes and Improvements

- **Session Profile Tagging Bug Fixed**: Resolved an issue introduced with named profiles where some tabs were not saved or displayed with the correct profile when saving sessions. Now, tabs are reliably saved and shown with their associated profile—Shared Universal, Named, or Private—according to the UI profile settings at launch time.

- **Improved Security Dialogs and User Experience:**: All security-related dialogs (master password setup, password protection toggle) now include a Cancel button and properly abort the operation if Cancel or the window close (X) is pressed. This ensures that no unintended changes occur if the user cancels at any step, and toggle actions are always reverted if the process is not completed.

- **Audio Support in Flatpak**: Added `pulseaudio` permission to the Flatpak manifest, enabling sound playback in the application.

- **Fullscreen Video Support**: Implemented full screen functionality for embedded and standalone videos, enhancing the media viewing experience.

- **Open Copied Link in New Tab**: Added a toolbar action and F11 shortcut to instantly open a copied link from the clipboard in a new tab.

- **Code Optimizations and Polishes**: Performed various code improvements and optimizations for better performance, stability, and maintainability.

---

## [v1.2.0] - 2025-06-20

### Major Features and Improvements

- **Named Shared Profiles**: Implemented contextual browsing environments allowing multiple tabs to share the same browsing context under meaningful labels like "Work," "Home," or "Research"
- Create and manage multiple named profiles via toolbar dropdown
- Each profile maintains separate cookies, cache, and browsing data
- Perfect for organizing different areas of digital life while allowing related tools to communicate
- Easily switch between profiles with the profile selector in toolbar

- **Integrated Ad Blocker**: Added comprehensive ad blocking functionality
- Toggle ad blocking on/off via Tools menu
- Blocks common advertising domains and scripts
- Improves page load times and reduces bandwidth usage
- Works across all profiles (named, private, and default)

- **Enhanced Browser Privacy**:
- Implemented custom request interceptor with standardized headers
- Configured secure default headers for all web requests
- Improved user agent consistency across browsing sessions

- **Profile Management Tools**:
- Added profile manager dialog for creating, deleting, and cleaning Named Shared Profiles
- Implemented named profiles data cleaning functionality to remove cookies and cache
- Added safety checks to prevent deleting named profiles in use by active sessions
- Improved named profile selection UI with clear visual indicators

- **UI Improvements**:
- Added visual indicators for active Named profile
- Improved toolbar layout with Named profile selector
- Enhanced profile switching experience
- Better integration between private toggle and named profiles

---

## [v1.1.0] - 2025-06-12

- Implemented a new symlink-based storage system that dramatically reduces disk space usage
- Profile data now uses symbolic links instead of copying entire directories, improving performance, speed and efficiency
- Added progress bar when saving sessions for better visual feedback and to prevent premature closure
- Implemented automatic cleanup of orphaned profile directories at startup (configurable in Tools menu)
- Added Help Menu documentation explaining the new storage system benefits and recommendations
- Performed minor code polishes

---

## [v1.0.1] - 2025-06-07

### Enhanced UI and functionality improvements

- Added fully functional URL bar with toggle visibility via eye icon in toolbar
- New feature to create website cards directly from the currently loaded URL
- Set dashboard to fixed size while keeping web view resizable for improved visual quality
- Fixed website card update button connection to proper slot function
- Improved theme handling for help menu items with temporary light theme switching
- Fixed critical QWebEngineView resizing bugs affecting display and performance
- Enhanced overall application layout with better size management
- Changed App summary to "Launch websites and sessions" uncapitilized to conform with Flathub's Quality Guidelines
- Changed default screenshot to "Main interface displaying organized bookmarks" which is a light theme screenshot to also conform with Flathub's Quality Guidelines

---

## [v1.0.0] - 2025-06-01

### Initial release of Jasmine Website and Session Manager

- Website and session management with organized card-based interface
- Complete session management with multi-tab restoration
- Private profile system for isolated browsing environments
- Multi-account support for simultaneous access to same services
- Built-in download manager with progress tracking
- Two-factor authentication (2FA) code generator
- Screenshot capture functionality
- Master password protection with SHA-256 encryption
- Data management and privacy controls
- Cross-platform Qt-based interface






