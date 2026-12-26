# YahooWeatherApp

An Android app, written in Java in early 2017, that shows the current weather for a city using Yahoo's weather API, with Google Places autocomplete for the city search.

![Main screen](app/src/main/java/prayashmishra/com/yahooweatherapp/mainAct.PNG)

## Status

Hobby project from 2017, not maintained, and **no longer works as built**: Yahoo retired the YQL endpoint the app calls (`query.yahooapis.com`) in January 2019. Treat it as reference code.

## Features

- Loads the weather for Toronto on start, then for any city you search
- City search box with Google Places autocomplete suggestions
- Shows temperature, condition, location and a condition icon
- Tap the temperature to switch between Celsius and Fahrenheit
- Checks for a network connection first and asks before exiting on Back

## Stack

- Java, Android SDK 24 (min SDK 21), AppCompat v7 24.2
- Android Gradle Plugin 2.2.3, Gradle 2.14.1 (wrapper included)
- `HttpURLConnection` + `org.json` for the Yahoo YQL and Google Places web APIs

## Project layout

| Path | What it holds |
| --- | --- |
| `app/src/main/java/.../MainActivity.java` | UI, Places autocomplete adapter, unit toggle |
| `app/src/main/java/.../service/YahooWeatherService.java` | Builds the YQL query and fetches the forecast on a background task |
| `app/src/main/java/.../data/` | Model classes (`Channel`, `Item`, `Condition`, `Units`) populated from JSON |
| `app/app-release.apk` | A prebuilt release APK from 2017 |

## Build

Open the project in Android Studio, or run `./gradlew assembleDebug`. The 2016-era Gradle plugin and wrapper need an old JDK (Java 8) and resolve dependencies from JCenter, which is now read-only, so a modern setup will need the build files upgraded.

The Google Places key is the `API_KEY` constant in `MainActivity.java`; use your own key there. The weather icons are looked up as `drawable/icon_<code>` resources, which are not in the repository, so add those drawables before running a source build.

## Install the prebuilt APK

Copy `app/app-release.apk` to an Android device (5.0 or newer) and open it to install. Weather loading will fail because of the retired Yahoo endpoint.

## Tests

Only the Android Studio template tests (`ExampleUnitTest`, `ExampleInstrumentedTest`).
