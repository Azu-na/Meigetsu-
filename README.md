# Meigetsu-
Meigetsu a powerful app for anime and manga tracking, streaming, and reading. Built with modern Android development practices using Kotlin and Jetpack Compose.


# 🎌 Meigetsu - Android Anime & Manga Tracker

<div align="center">
  <img src="https://img.shields.io/badge/Android-8.0+-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/Kotlin-1.9+-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Jetpack_Compose-1.5+-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge" alt="License: MIT">
</div>

<br/>

A powerful hybrid Android app combining the best features of **CloudStream** and **Mihon (Tachiyomi)** for anime and manga tracking, streaming, and reading. Built with modern Android development practices using Kotlin and Jetpack Compose.

## ✨ Features

### 🏠 Home Tab
- **Live Release Schedule**: Real-time anime and manga release calendar
- **Countdown Timers**: Never miss new episodes or chapters
- **Personalized Feed**: AI-powered content recommendations
- **Continue Watching/Reading**: Pick up right where you left off
- **Seasonal Anime Carousel**: Discover trending shows

### 📚 Library Tab
- **Unified Library**: Manage anime, manga, and favorite characters
- **Advanced Filtering**: By status (watching, completed, etc.), genre, rating
- **Smart Sorting**: Title, rating, last watched, custom order
- **Progress Tracking**: Automatic episode and chapter progress
- **Personal Notes & Ratings**: Track your thoughts and scores
- **Watch History Timeline**: Visual timeline of your viewing history
- **Custom Tags**: Organize content your way
- **MAL/AniList Sync**: Seamless synchronization with MyAnimeList and AniList

### 🔄 Updates Tab
- **Batch Refresh**: Update all your library content at once
- **Smart Notifications**: Get notified about new episodes and chapters
- **Update Filters**: Filter by source, date, type
- **One-tap Download**: Quick access to new content

### 🔍 Browse Tab
- **Dual Layouts**:
  - Netflix-style cards for anime
  - Webtoon-style vertical scrolling for manga
- **Extension Support**: Compatible with Mihon/Tachiyomi extension repos
- **Global Search**: Search across all installed extensions
- **Advanced Search**: Filters, genres, year, status, and more
- **Source Selector**: Easy switching between content sources

### ⚙️ Settings Tab
- **Extension Manager**: Install, update, and manage extensions
- **Theme System**: 5 built-in themes + custom theme maker
- **Discord Integration**: Rich presence and community links
- **Statistics Dashboard**: Charts and heatmaps of your activity
- **Cloud Backup**: Never lose your data
- **Data Export/Import**: Move your data between devices
- **Developer Console**: Advanced settings and debugging

## 🎨 Themes

### Built-in Themes
1. **Discord Night** - Familiar Discord-inspired dark theme
2. **Glass Aurora** - Modern glassmorphism with aurora gradients
3. **AMOLED Void** - Pure black for OLED displays
4. **Sakura Light** - Cherry blossom-inspired light theme
5. **Cyber Neon** - Futuristic neon cyberpunk aesthetic

### Theme Maker
Create your own custom themes with:
- **Live Preview**: See changes in real-time
- **Color Pickers**: Full control over all colors
- **Effect Controls**: Blur, transparency, shadows
- **Typography**: Font family and size customization
- **Special Effects**: Glassmorphism, AMOLED mode, animations
- **Export/Import**: Share themes with friends

## 📹 Video Player Features

- **Multiple Quality Options**: Auto-select or manual quality selection
- **Auto Skip Intro/Outro**: Intelligent detection and skipping
- **Subtitle Support**: Multiple subtitle tracks with customization
- **Gesture Controls**: Swipe for volume, brightness, and seeking
- **Playback Speed**: Adjust speed from 0.25x to 2x
- **Picture-in-Picture**: Watch while multitasking
- **Chromecast Support**: Cast to your TV
- **Smart Recommendations**: Next episode suggestions

## 📖 Manga Reader Features

- **Multiple Reading Modes**:
  - Vertical scroll
  - Webtoon (long strip)
  - Paged (left-to-right or right-to-left)
- **AI Panel Zoom**: Intelligent panel detection and zoom
- **Gesture Controls**: Tap zones for navigation
- **Reading Direction**: Support for all manga formats
- **Bookmark Pages**: Save important moments
- **Chapter Preloading**: Smooth reading experience

## 🔧 Tech Stack

### Core
- **Language**: Kotlin
- **UI Framework**: Jetpack Compose
- **Architecture**: MVVM + Clean Architecture
- **Dependency Injection**: Hilt

### Data
- **Local Database**: Room
- **Networking**: Retrofit + OkHttp
- **Serialization**: Gson
- **Image Loading**: Coil

### Media
- **Video Player**: ExoPlayer (Media3)
- **Image Processing**: Android Graphics API

### Async
- **Coroutines**: Kotlin Coroutines
- **Reactive Streams**: Flow

### Other
- **Navigation**: Navigation Compose
- **DataStore**: Preferences DataStore
- **WorkManager**: Background tasks

## 📁 Project Structure

```
azuna/
├── app/src/main/java/com/azuna/
│   ├── data/              # Data layer (Room, Retrofit, Repositories)
│   ├── domain/            # Business logic (Use Cases)
│   ├── ui/                # Presentation layer (Compose UI, ViewModels)
│   ├── extensions/        # Extension system
│   ├── player/            # Video player implementation
│   ├── reader/            # Manga reader implementation
│   ├── sync/              # MAL/AniList sync
│   ├── notifications/     # Notification system
│   └── di/                # Dependency injection modules
├── docs/                  # Documentation
└── buildSrc/              # Build configuration
```

## 🗄️ Database Schema

### Core Entities
- **AnimeEntity**: Complete anime metadata and progress
- **MangaEntity**: Manga metadata and reading progress
- **EpisodeEntity**: Episode details and watch status
- **ChapterEntity**: Chapter details and read status
- **CharacterEntity**: Character information
- **VoiceActorEntity**: Voice actor details
- **WatchHistoryEntity**: Viewing history tracking
- **ReadingHistoryEntity**: Reading history tracking
- **ExtensionEntity**: Installed extensions
- **ThemeEntity**: Custom theme configurations

See [DATABASE_SCHEMA.md](docs/DATABASE_SCHEMA.md) for complete schema documentation.

## 🏗️ Architecture

Azuna follows **Clean Architecture** with clear separation of concerns:

### Layers
1. **Presentation Layer**: Jetpack Compose UI + ViewModels
2. **Domain Layer**: Use Cases + Business Logic
3. **Data Layer**: Repositories + Data Sources

### Patterns
- **MVVM**: Unidirectional data flow
- **Repository Pattern**: Single source of truth
- **Use Case Pattern**: Single-responsibility business logic
- **Observer Pattern**: Reactive updates with Flow

See [ARCHITECTURE.md](docs/ARCHITECTURE.md) for detailed architecture documentation.

## 🔌 Extension System

Fully compatible with **Mihon/Tachiyomi** extension repositories:

```kotlin
interface AnimeSource {
    fun fetchPopularAnime(page: Int): Observable<AnimesPage>
    fun fetchLatestUpdates(page: Int): Observable<AnimesPage>
    fun fetchSearchAnime(page: Int, query: String, filters: AnimeFilterList): Observable<AnimesPage>
    fun fetchAnimeDetails(anime: SAnime): Observable<SAnime>
    fun fetchEpisodeList(anime: SAnime): Observable<List<SEpisode>>
    fun fetchVideoUrl(episode: SEpisode): Observable<List<Video>>
    fun getFilterList(): AnimeFilterList
}
```

See [EXTENSION_API.md](docs/EXTENSION_API.md) for creating custom extensions.

## 📊 Statistics & Analytics

- **Watch Time Charts**: Daily, weekly, monthly viewing statistics
- **Reading Heatmap**: GitHub-style activity heatmap
- **Genre Distribution**: Pie charts of your favorite genres
- **Progress Overview**: Completion rates and milestones
- **Streak Tracking**: Consecutive days watched/read
- **Year in Review**: Annual statistics summary

## 🔄 Sync & Backup

### Sync Services
- **MyAnimeList (MAL)**: Two-way sync with MAL account
- **AniList**: Two-way sync with AniList account
- **Discord Rich Presence**: Show what you're watching

### Backup Options
- **Cloud Backup**: Automatic encrypted cloud backup
- **Local Export**: Export to JSON file
- **Auto Backup**: Scheduled automatic backups
- **Selective Restore**: Choose what to restore

## 🚀 Getting Started

### Prerequisites
- Android Studio Hedgehog | 2023.1.1 or newer
- JDK 17 or newer
- Android SDK 26 (Android 8.0) or newer

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/azuna.git
cd azuna
```

2. **Open in Android Studio**
```bash
studio .
```

3. **Sync Gradle**
- Wait for Gradle sync to complete
- Download any missing dependencies

4. **Run the app**
- Connect an Android device or start an emulator
- Click Run or press Shift+F10

### Building

```bash
# Debug build
./gradlew assembleDebug

# Release build
./gradlew assembleRelease

# Run tests
./gradlew test

# Run instrumented tests
./gradlew connectedAndroidTest
```

## 📦 Dependencies

### Major Dependencies
```gradle
// UI
implementation "androidx.compose.ui:ui:1.6.0"
implementation "androidx.compose.material3:material3:1.2.0"

// Architecture
implementation "androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0"
implementation "androidx.navigation:navigation-compose:2.7.6"

// Dependency Injection
implementation "com.google.dagger:hilt-android:2.50"
kapt "com.google.dagger:hilt-compiler:2.50"

// Database
implementation "androidx.room:room-runtime:2.6.1"
implementation "androidx.room:room-ktx:2.6.1"
kapt "androidx.room:room-compiler:2.6.1"

// Networking
implementation "com.squareup.retrofit2:retrofit:2.9.0"
implementation "com.squareup.okhttp3:okhttp:4.12.0"

// Image Loading
implementation "io.coil-kt:coil-compose:2.5.0"

// Media Player
implementation "androidx.media3:media3-exoplayer:1.2.0"
implementation "androidx.media3:media3-ui:1.2.0"
```

See `build.gradle.kts` for complete dependency list.

## 🧪 Testing

### Unit Tests
```kotlin
// ViewModel tests
class HomeViewModelTest {
    @Test
    fun `getContinueWatching returns correct anime list`() { }
}

// Use case tests
class GetContinueWatchingUseCaseTest {
    @Test
    fun `returns anime with in-progress episodes`() { }
}
```

### UI Tests
```kotlin
@Test
fun `home screen displays continue watching section`() {
    composeTestRule.setContent {
        HomeScreen(continueWatching = testData)
    }
    composeTestRule.onNodeWithText("Continue Watching").assertIsDisplayed()
}
```

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) for details on:
- Code of Conduct
- Development process
- Pull request process
- Coding standards

### Development Setup
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **CloudStream**: Inspiration for anime streaming features
- **Mihon/Tachiyomi**: Extension system and manga reader inspiration
- **Material Design 3**: UI design guidelines
- **Android Jetpack**: Modern Android development

## 📞 Contact & Support

- **Discord**: [Join our community](https://discord.gg/JskMdb4cS)


## 🗺️ Roadmap

### v1.0 (Current)
- [x] Core anime/manga tracking
- [x] Extension system
- [x] Video player with auto-skip
- [x] Manga reader with multiple modes
- [x] Theme system with 5 themes
- [x] MAL/AniList sync

### v1.1 (Planned)
- [ ] Offline download manager
- [ ] Advanced AI recommendations
- [ ] Watch parties (sync viewing with friends)
- [ ] Custom lists and collections
- [ ] Import from other trackers

### v2.0 (Future)
- [ ] Android TV support
- [ ] Wear OS companion app
- [ ] Social features (friends, activity feed)
- [ ] Community reviews and ratings
- [ ] Multi-account support

## 📸 Screenshots

_Coming soon_

## ⚠️ Disclaimer

Meigetsu is a content aggregator and does not host any anime or manga content. All content is sourced from third-party extensions. Users are responsible for complying with their local laws regarding content consumption.

---

<div align="center">
  <p>Made with ❤️ by the Meigetsu™ Team</p>
  <p>⭐ Star this repo if you find it helpful!</p>
</div>
