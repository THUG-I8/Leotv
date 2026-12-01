# Leo TV
AMOLED black + red IPTV/M3U player for Android. Ships with no channels or content; you add your own sources (only ones you have the right to use).
Features: M3U/M3U8 import from URL, file or Xtream login, auto-refresh 24h, channel/movie/series tabs, search, group chips, favorites (long press), continue watching, Media3 player (HLS/TS/MP4), YouTube tab (native YTXTube embedded as a regular tab, Leo AMOLED + red palette throughout), parental PIN, buffer setting.
Not yet: EPG guide display, Matches scores.
## Build
Needs JDK 17, Android SDK (platform 37, build-tools 34+), Gradle 9.7.1. Needs about 3GB RAM free, or lower org.gradle.jvmargs.
The ytx/ module is YTXTube (GPL-3.0, github.com/Koustubh12345/YTXTube) used as a library; the YouTube tab opens it.
    echo "sdk.dir=/path/to/sdk" > local.properties
    gradle assembleDebug   # app/build/outputs/apk/debug/app-debug.apk
Or open the folder in Android Studio and press Run.
License: GPL-3.0.
