# MyMusic

MyMusic is a modern, native Android music streaming application built entirely with Kotlin and Jetpack Compose. It follows Material 3 design guidelines to provide a clean, cohesive user interface. The app supports online streaming, local caching, offline downloads, and playlist management.

[Insert Demo Video Here]

## Screenshots

| Home Screen | Player UI | Search | Settings |
| --- | --- | --- | --- |
| <img width="518" height="1098" alt="image" src="https://github.com/user-attachments/assets/a300c927-ee23-4e34-a601-ffac70011a66" /> | <img width="508" height="1094" alt="image" src="https://github.com/user-attachments/assets/781f660f-bdd9-4552-952e-f957829ef8cc" /> | <img width="510" height="1091" alt="image" src="https://github.com/user-attachments/assets/eea6b2be-40b0-4ee3-a208-b03fdaba389d" /> | <img width="500" height="1100" alt="image" src="https://github.com/user-attachments/assets/454d4ef2-25da-4186-98ca-5f0fb4d18fd6" /> |

## Video
[Watch here](https://drive.google.com/file/d/1CFZtVaakIRA7zap7MidpqLmZ1j7DwZpl/view?usp=drivesdk)

## Features

**Playback & Audio**

* **Seamless Streaming:** Streams high-quality audio directly using the ExoPlayer (Media3) engine.
* **Crossfade Support:** Custom implementation for crossfading between tracks with adjustable duration.
* **Gapless Playback:** Smooth media transitions using Media3 session architecture.
* **Background Playback:** Continues playing audio via a foreground service even when the app is closed.

**Content Management**

* **Global Search:** Search for songs, albums, artists, and playlists simultaneously.
* **Downloads:** Fully functional download manager for offline playback, handling prioritization and automatic retries.
* **Caching:** Automatic caching of streamed content to save bandwidth, with configurable size limits.
* **Queue Management:** Dynamic queue supporting drag-and-drop reordering and swipe-to-remove gestures.

**Personalization**

* **Playlists:** Create custom playlists, add/remove songs, and edit descriptions.
* **Favorites:** Quickly mark songs as favorites.
* **Theming:** Supports Light, Dark, and System default themes.
* **Quality Control:** Select preferred audio quality for streaming and downloads (e.g., 96kbps, 160kbps, 320kbps).

## Tech Stack

* **Language:** Kotlin
* **UI Toolkit:** Jetpack Compose (Material 3)
* **Dependency Injection:** Dagger Hilt
* **Architecture:** MVVM (Model-View-ViewModel) with Repository pattern
* **Asynchronous Programming:** Kotlin Coroutines and Flow
* **Local Database:** Room Database (caching songs, playlists, download queues)
* **Networking:** Retrofit with OkHttp
* **Image Loading:** Coil
* **Audio Engine:** Android Media3 (ExoPlayer)
* **Preferences:** Jetpack DataStore

## Architecture

The application follows Clean Architecture principles:

1. **Data Layer:** Handles data sourcing from the API (`JioSaavnApi`) and local persistence (`MusicDatabase`). Includes `DownloadManager` and `CacheManager` for file operations.
2. **Domain/Repository Layer:** The `MusicRepository` acts as the single source of truth, mediating between the API and local database.
3. **UI/Presentation Layer:** Built with Jetpack Compose. Each screen (Home, Search, Player) has a corresponding ViewModel exposing UI state via `StateFlow`.

## Setup and Installation

1. Clone the repository.
2. Open the project in Android Studio (Ladybug or newer recommended).
3. Sync the Gradle project.
4. Ensure your device/emulator is running Android 8.0 (Oreo) or higher.
5. Build and Run the `app` module.

**Note:** This project uses a custom endpoint (`https://saavn.sumit.co/`) for music data. Ensure this endpoint is reachable from your network.

Download the APK from the releases: [Download here](https://github.com/vasanthbanoth/kt-music-player/releases/download/latest/app-release.apk)
