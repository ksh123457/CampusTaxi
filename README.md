# Campus Taxi

Android / Kotlin capstone project — Keimyung University.

## Overview
Campus Taxi is a demonstration taxi-booking app with Firebase email/password authentication, fixed campus pickup and destination choices, demo route and fare previews, Firebase-backed booking requests and dispatcher-controlled trip states. Completed and cancelled trips are stored locally; completed trips support simulated payment and receipt reopening. No real driver dispatch or payment processing is performed.

## Development and test environment
- Application ID: `edu.kmu.campustaxi`
- Android SDK: compile/target 35; minimum API 26
- Tested device: Android Studio Medium Phone emulator, API 37
- JDK 17; Gradle 8.9; Android Gradle Plugin 8.7.2; Kotlin 1.9.24

## Firebase configuration
1. Create a Firebase project and register an Android app with package `edu.kmu.campustaxi`.
2. Enable Email/Password authentication and create a Realtime Database in locked mode.
3. Publish the supplied `database.rules.json` in the database Rules tab. Do not make the database public.
4. Copy `firebase.properties.example` to `firebase.properties` in the project root. Replace the four placeholders with your own Firebase project values: API_KEY, APP_ID, PROJECT_ID, DATABASE_URL. Obtain the first three from the Android client configuration and the exact database URL from the Realtime Database console.
5. Sync Gradle and rebuild after changing the configuration. The submitted source does not include private project configuration, test account passwords, signing keys, or service-account credentials.

## Build and run (Windows)
Open this directory in Android Studio, install Android SDK 35, and select JDK 17 for Gradle. Run the following in the project terminal:

```powershell
.\gradlew.bat testDebugUnitTest
.\gradlew.bat assembleDebug
```

Install `app/build/outputs/apk/debug/app-debug.apk` or run the app using Android Studio. Register a test account in your configured Firebase project.

## Demo dispatcher workflow
Select two different catalog locations, choose Standard or Large, preview the route and submit a booking. Copy the request ID and user UID. Confirm the request exists under `bookingRequests/<uid>/<requestId>`.

In Firebase Console, create `trips/<uid>/<requestId>` with the following example fields for a Standard demo ride:

```json
{"status":"SEARCHING","fareWon":5400,"driver":"Demo Driver","updatedAt":1,"note":"Waiting for dispatch"}
```

Use 7400 for the corresponding Large demo ride. Update status, updatedAt and note through ASSIGNED (2), ARRIVING (3), IN_PROGRESS (4), COMPLETED (5). The revision counter must increase. In Activity, open the completed record, simulate payment and reopen the receipt. For cancellation, create a fresh booking, request cancellation while SEARCHING, check the matching cancellation request, and update that trip to CANCELLED with an increased revision. Do not reuse terminal trip IDs.

## Implementation fixes and verification
The reservation lookup handles an empty Firebase response without treating it as a Retrofit null-body error. The Account screen switch configuration was corrected to prevent a crash. The final project must be built from the updated local source.

The recorded demonstration covers login, route preview, booking, dispatcher state changes reflected in the app, simulated payment, receipt reopening, accepted cancellation and account registration/sign-out. The submitted test results are generated from the local Gradle reports. See the remaining issues file for checks not fully evidenced.

## Demonstration Video

[Watch the Campus Taxi Demo on YouTube](https://youtu.be/3QCYJeEeAoI)
