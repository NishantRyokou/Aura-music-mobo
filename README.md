# Aura-music-mobo
Android version of Aura music
# Aura Music
A modern Android music player streaming from YouTube Music with multi-source lyrics support, Last.fm scrobbling, Discord RPC integration, and offline downloads. Built with Jetpack Compose and Clean Architecture.
## Quick Start

```bash
./gradlew build
./gradlew installDebug
```

## Features
- 🎵 YouTube Music streaming
- 📝 Multi-source lyrics (YouTube, KuGou, LrcLib, BetterLyrics, SimpMusic)
- 📊 Last.fm scrobbling
- 🎮 Discord Rich Presence
- 💾 Offline downloads
- 🎨 Dynamic theming
- 📱 Material 3 UI

## Architecture
Clean Architecture with layered structure:
- **Core**: App-wide components
- **Data**: Database & repositories
- **Domain**: Business logic
- **Presentation**: UI & ViewModels
- **Features**: Feature modules

## License
GPL-3.0
