# Bhagavad Gita

<p align="center">
  <img src="assets/play-store/feature_graphic.webp" width="760" alt="Bhagavad Gita in Sanskrit, Hindi and English"/>
</p>

Read all 18 chapters and 701 verses of the Bhagavad Gita in Sanskrit with Hindi and English translations, and listen to the recitation of each verse.

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Get_the_app-202124?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.practice.gita)

## Reading a verse

Open **Today’s Verse** from Home to read it in full screen, or choose a chapter and verse. Each verse has its transliteration, English word meanings, translations from seven translators and commentary from 16 writers. Every chapter has a summary in Hindi and English.

Bookmark a verse to return to it later, or share it as an image in one of five layouts. Choose light or dark mode in Settings, and pick the times for daily reminders.

## Listening

Play the Sanskrit recitation of a verse, or turn on auto-play to continue through the chapter. Audio streams over the internet.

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

The app uses Kotlin, Jetpack Compose and Navigation 3. ViewModels manage screen state, Koin supplies dependencies and DataStore saves preferences. AdMob serves compact native image and video ads with a banner fallback.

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

<table>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_01.webp" width="250" alt="A verse in Sanskrit with its transliteration and translations"/></td>
    <td align="center"><img src="assets/play-store/screenshot_02.webp" width="250" alt="All 18 chapters and 701 verses"/></td>
    <td align="center"><img src="assets/play-store/screenshot_03.webp" width="250" alt="Hindi and English meanings, with 7 translations to compare"/></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_04.webp" width="250" alt="Listen to each verse in Sanskrit"/></td>
    <td align="center"><img src="assets/play-store/screenshot_05.webp" width="250" alt="A verse for today on the Home screen"/></td>
    <td align="center"><img src="assets/play-store/screenshot_06.webp" width="250" alt="Share a verse as an image in 5 layouts"/></td>
  </tr>
</table>
