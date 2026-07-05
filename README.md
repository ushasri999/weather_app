# Weather App

An Android app built with Jetpack Compose that lets you search for any city and see its current weather, powered by the [WeatherAPI](https://www.weatherapi.com/) `current.json` endpoint.

## Features

- Search for weather by city/location name
- Displays on a successful search:
  - Location name and country
  - Current temperature (°C)
  - Condition icon and description (e.g. "Cloudy")
  - Humidity, wind speed, UV index, precipitation
  - Local time and local date
- Shows a clear error state ("Failed to load data") when the city can't be found or the request fails

## Screenshots

| Success | Error |
|---|---|
| ![Success](screenshots/success.png) | ![Error](screenshots/error.png) |

## Tech stack

- Kotlin + Jetpack Compose (Material 3)
- MVVM with `ViewModel` and `LiveData`
- [Retrofit](https://square.github.io/retrofit/) + Gson for networking
- [Coil](https://coil-kt.github.io/coil/) for loading the weather condition icon

## API

Weather data comes from the WeatherAPI `current.json` endpoint:

```
GET https://api.weatherapi.com/v1/current.json?key={API_KEY}&q={city}
```

The API key is configured in `app/src/main/java/com/example/weatherapp/api/Constant.kt`. Get your own free key at [weatherapi.com](https://www.weatherapi.com/) if you need to replace it.

## Getting started

1. Clone the repo and open it in Android Studio.
2. Set your WeatherAPI key in `Constant.kt`.
3. Run the `app` module on an emulator or device.
