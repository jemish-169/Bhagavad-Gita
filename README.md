# Bhagavad Gita

Read all 18 chapters of the Bhagavad Gita with Hindi and English translations, or listen to a verse and its translation.

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Get_the_app-202124?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.practice.gita)

## Reading a verse

Open **Today’s Verse** from Home to read it in full screen, or choose a chapter and verse. You can compare translations from seven translators and explore commentary from 15 writers.

Bookmark a verse to return to it later, or share it with family and friends. You can change the reading theme in Settings.

## How the reader loads a verse

The app stores chapters, verses, translations and commentary in a local Room database. Once the text has loaded, you can return to it offline.

```mermaid
flowchart LR
    A[Supabase] --> B[Repositories]
    B <--> C[Room cache]
    B --> D[Verse detail use case]
    D --> E[ViewModel] --> F[Verse reader]
```

## Android development

The app uses Kotlin, Jetpack Compose and Navigation 3. ViewModels manage screen state, Koin supplies dependencies and DataStore saves preferences. AdMob serves native ads with a banner fallback.

## Testing and performance

Tests cover chapter loading and the verse details shown in the reader. Jetpack Macrobenchmark measures how long the app takes to open.

| Area | Tools |
| --- | --- |
| Screen tests | Roborazzi captures screenshots on Robolectric for visual comparisons. |
| Test coverage | Kover reports which code the tests exercise. |
| Startup and scrolling | Baseline Profiles precompile frequently used code. JankStats flags slow frames in debug builds. |
| Debugging | LeakCanary detects memory leaks. |
| Production monitoring | Firebase Crashlytics records crashes and handled errors. Firebase Performance Monitoring measures startup and network request times. |

## Screenshots

<table><tr>
    <td align="center"><img src="assets/play-store/screenshot_01.webp" width="250" alt="Bhagavad Gita Google Play screenshot 1"/></td>
    <td align="center"><img src="assets/play-store/screenshot_02.webp" width="250" alt="Bhagavad Gita Google Play screenshot 2"/></td>
    <td align="center"><img src="assets/play-store/screenshot_03.webp" width="250" alt="Bhagavad Gita Google Play screenshot 3"/></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_04.webp" width="250" alt="Bhagavad Gita Google Play screenshot 4"/></td>
    <td align="center"><img src="assets/play-store/screenshot_05.webp" width="250" alt="Bhagavad Gita Google Play screenshot 5"/></td>
    <td align="center"><img src="assets/play-store/screenshot_06.webp" width="250" alt="Bhagavad Gita Google Play screenshot 6"/></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_07.webp" width="250" alt="Bhagavad Gita Google Play screenshot 7"/></td>
  </tr>
</table>
