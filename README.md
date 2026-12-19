# Weather Outfit Advisor

A native Android weather home-screen widget that turns local weather conditions into practical outfit suggestions. It combines current conditions, a short hourly outlook, sunrise/sunset times, and a clothing recommendation in a compact **Midnight Luxury** navy-and-gold design.

## Features

- **Local weather:** current temperature, feels-like temperature, humidity, wind speed, precipitation probability, and condition summary.
- **Weather symbols:** a simple icon representing the current weather condition.
- **Outfit advice:** clothing suggestions based primarily on apparent temperature, with adjustments for rain and stronger wind.
- **Hourly outlook:** the next three available hourly forecast entries, including a weather symbol and temperature.
- **Sunrise and sunset:** local daily sunrise and sunset times.
- **Last refreshed time:** shows when the widget data was last updated.
- **Home-screen widget:** implemented with Android `AppWidgetProvider` and `RemoteViews` for launcher compatibility.
- **Background refresh:** WorkManager schedules periodic updates every 30 minutes; Android may defer execution because of battery and background-work policies.
- **Manual refresh:** open the app and tap **Refresh Weather Now** to request an immediate update.

## Technology

- Kotlin
- Native Android App Widgets (`AppWidgetProvider` and `RemoteViews`)
- AndroidX WorkManager
- Google Play Services Location
- Open-Meteo Forecast API
- GitHub Actions for automated APK builds

## Weather data

Weather forecasts are retrieved from [Open-Meteo](https://open-meteo.com/) over HTTPS. The app requests current conditions, hourly forecast data, and daily sunrise/sunset values.

The app uses the device's last known location when location permission is available. If a location cannot be obtained, it falls back to approximate Howrah coordinates:

- Latitude: `22.5958`
- Longitude: `88.2636`

The fallback is approximate and should not be treated as a precise device location.

## Permissions

- `INTERNET` — retrieve weather data.
- `ACCESS_COARSE_LOCATION` — use approximate location.
- `ACCESS_FINE_LOCATION` — use precise location when granted.

Location is used to request the local forecast. This project does not implement a location-history service or upload location history.

## Installation

1. Download the latest `Weather-Outfit-Advisor-APK` artifact from the repository's [GitHub Actions runs](https://github.com/arghacrypto-99/Weather-Widget/actions).
2. Install the APK on an Android device. Allow installation from the source used to download it if Android asks.
3. Open **Weather Outfit Advisor** and grant location permission.
4. Long-press the home screen, open **Widgets**, find **Weather Outfit Advisor**, and add the widget.
5. Open the app and tap **Refresh Weather Now** for the first forecast.

When replacing an older build, install the new APK over the existing app if Android permits it. If the widget layout does not update, remove the old home-screen widget and add it again.

## Build

The repository uses GitHub Actions to build a debug APK. A push affecting the Android source archive or workflow triggers the build. You can also start the workflow manually from the **Actions** tab.

The workflow currently:
1. Sets up Java 17 and Android SDK Platform 35.
2. Extracts `WeatherOutfitAdvisor-Android-Source.zip`.
3. Applies the current native widget, refresh-worker, and app implementation from the workflow.
4. Builds the debug APK with Gradle.
5. Uploads the APK as the `Weather-Outfit-Advisor-APK` workflow artifact.

The generated APK is a debug build, not a Play Store release. For a production release, configure a properly signed release build and protect the signing credentials.

## Refresh behaviour and limitations

- The periodic refresh interval is 30 minutes, but WorkManager is not an exact clock. Android can delay background work due to Doze mode, battery optimisation, connectivity, or system scheduling.
- Manual refresh requests a one-time worker; it still needs an available network connection.
- Location uses the last known device location. If Android has no recent location available, the app uses the approximate Howrah fallback.
- Weather descriptions and outfit suggestions are rule-based guidance, not a guarantee of actual conditions or a substitute for checking severe-weather alerts.

## Repository

[arghacrypto-99/Weather-Widget](https://github.com/arghacrypto-99/Weather-Widget)

## Credits

Weather data provided by [Open-Meteo](https://open-meteo.com/).
