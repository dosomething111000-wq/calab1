# Premium Calculator — MJH

A clean Android calculator for addition, subtraction, multiplication and division.

## Build
Open this folder in Android Studio and build the `app` debug APK, or use a ZIP-to-APK tool that supports Gradle Android projects.

## Build fix
This project deliberately uses the built-in Android platform theme `android:style/Theme.Material.Light.NoActionBar`. It does not reference `Theme.AppCompat.DayNight.NoActionBar` and does not require the AppCompat library, fixing the missing-theme AAPT resource-linking error shown in the supplied screenshot.

Footer credit: Developed by MJH.
