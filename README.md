# GoStep

**Repository name:** `A209930_Syamim_Norizal_Project2`
**SDG 3: Good Health and Well-being** (Target 3.4: prevent non-communicable diseases and promote well-being)

GoStep is an Android step-tracking app built with Kotlin and Jetpack Compose. It helps people in Malaysia
build a regular walking habit by measuring steps with the phone's sensor, advising when the weather is good
for a walk, saving personal progress on the device, and adding social motivation through a cloud leaderboard.

| | |
|---|---|
| **Student** | Ahmad Syamim bin Hamdan |
| **Matric No.** | A209930 |
| **Course** | TK2323 / TM2213 Mobile Programming |
| **Instructor** | Dr. Norizal |

## 1. SDG Problem Statement

**Problem.** Physical inactivity and excess body weight are rising in Malaysia. The 2023 National Health and
Morbidity Survey (NHMS) found that 54.4% of Malaysian adults are overweight or obese and 29.9% are
physically inactive. Many people have no simple way to measure how active they are, they skip walks when the
weather looks bad, and they lose motivation when they exercise alone.

**Why it matters.** Inactivity increases the risk of non-communicable diseases such as cardiovascular disease,
cancer and diabetes. If daily habits do not improve, these conditions will keep growing, reducing quality of
life and adding pressure on healthcare services. This is the focus of SDG 3, which aims to reduce premature
deaths from non-communicable diseases through prevention.

**Solution.** GoStep makes daily movement easy to measure, easy to plan and more motivating.

## 2. How the New Features Help the Problem

| Problem | New feature in Project 2 | Technology |
|---|---|---|
| People do not know how active they are | **Motion Detector** counts steps from the accelerometer and adds them to the daily total | Android SensorManager (accelerometer) |
| Bad or hot weather becomes an excuse not to walk | **Walk Weather** shows live weather for Klang with simple walking advice | Retrofit + Open-Meteo REST API |
| Progress is lost when the app is closed, and tracking needs to work offline | Activities, goal, name and steps are **saved permanently** on the phone | Room (Entity, DAO, Database, Repository) |
| People lose motivation when exercising alone | **Community Challenge** shares steps to a live leaderboard | Firebase Cloud Firestore |

## 3. Screens (10)

1. **Today**: dashboard, weekly chart, quick actions
2. **Training**: set the daily step goal
3. **Profile**: name and progress summary
4. **Day Details**: details of one day (route argument `dayIndex`)
5. **Log Activity**: form that saves an activity to Room
6. **Activity History**: list of saved activities
7. **Activity Detail**: one activity (route argument `activityId`)
8. **Walk Weather**: live data from the web API
9. **Motion Detector**: live accelerometer reading and step counting
10. **Community Challenge**: Firestore leaderboard

## 4. Technical Overview

- **Local persistence (Room):** `ActivityEntity` and `ProfileEntity`, with DAOs that return `Flow`, a singleton
  `GoStepDatabase`, and `ActivityRepository`.
- **Web API (Retrofit):** `WeatherApi` calls Open-Meteo; the response is parsed with Gson into
  `WeatherResponse`; the screen state is `WeatherUiState` (Loading, Success, Error).
- **Sensor:** `SensorManager` with a `SensorEventListener` on `TYPE_ACCELEROMETER`. A step is counted when
  the acceleration magnitude passes `STEP_THRESHOLD` (11.5 m/s²). The listener is registered on resume and
  unregistered on pause.
- **Cloud (Firestore):** `CommunityRepository` writes one document per user to the `community_steps`
  collection and listens for live updates with `callbackFlow`.
- **Architecture:** UI (Compose) → `StepViewModel` (StateFlow) → repositories → Room / Retrofit / Firestore.
  Navigation uses Navigation Compose with all routes defined in one `Routes` object.

```
com.example.gostep
├── MainActivity.kt            Routes + NavHost
├── StepViewModel.kt           single ViewModel, StateFlow
├── Screens.kt                 Today, Training, Profile, Day Details
├── ActivityScreens.kt         Log Activity, History, Activity Detail
├── Project2Screens.kt         Weather, Motion, Community
├── Components.kt              reusable composables
├── data/                      Room: Entity, DAO, Database, Repository
├── network/                   Retrofit: API interface, models, UI state
├── cloud/                     Firestore: CommunityEntry, CommunityRepository
└── ui/theme/                  Material 3 theme (Color, Type, Shapes, Theme)
```

## 5. Setup Instructions

1. Clone this repository and open it in **Android Studio**. Let Gradle sync (minSdk 24).
2. The repository includes `app/google-services.json` so the project builds. To use your own Firebase
   project, create one at console.firebase.google.com, add an Android app with package name
   `com.example.gostep`, and replace the file in `app/`.
3. In the Firebase console, create a **Cloud Firestore** database in **test mode**.
4. Run on an emulator or a physical device with an internet connection.

**Testing the sensor.** On a physical phone, open *Motion Detector*, press **Start** and walk or shake the
phone. On the emulator, open *Extended controls > Virtual sensors* and move the device in the *Move* panel.

## 6. Notes and References

- Firestore rules are in **test mode** (open access) for learning only. Do not use them in production.
- Weather data: Open-Meteo (https://open-meteo.com), no API key required.
- Health statistics: NHMS 2023, Malaysia.
- AI assistance: Claude (Anthropic) was used to help generate and debug parts of the code. I reviewed the
  code, tested it and can explain and modify it.
