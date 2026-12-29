<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="Type-safe navigation in Compose icon">
</p>

<h1 align="center">Type-safe navigation in Compose</h1>

<p align="center">
  Pass a Kotlin object between two Compose destinations.
</p>

<p align="center">
  <img alt="Android API 29+" src="https://img.shields.io/badge/Android-API%2029%2B-26885E?logo=android&amp;logoColor=white">
  <img alt="Language Kotlin" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&amp;logoColor=white">
  <img alt="UI Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&amp;logoColor=white">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

A destination can declare the data it needs in its constructor. Here, `Routes.SecondScreen` takes a `ScreenInfo` object. A custom navigation type handles serialization, and the destination reads the arguments with `toRoute`.

## Try it

Install Android SDK Platform 34. Use a device or emulator running API 29 or later.

```sh
sh gradlew :app:installDebug
```

Tap **Go forward** and filter Logcat by `SecondScreen`. Look for the route `SecondRoute` and ID `1`. The app logs the decoded arguments and displays a **Go back** button.

## Where to look

- [AppNavigation.kt](app/src/main/java/com/tomas/repcik/type_safe_navigation_jetpack_compose/AppNavigation.kt) defines the serializable routes, maps the custom argument type, and logs the decoded value.
- [Screens.kt](app/src/main/java/com/tomas/repcik/type_safe_navigation_jetpack_compose/Screens.kt) keeps the composables independent of the navigation controller.

[Read the original tutorial](https://medium.com/proandroiddev/jetpack-compose-screen-navigation-with-type-safety-337ec177026e)
