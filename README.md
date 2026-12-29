⏱️ Interval Timer

A customizable Android interval timer built with Kotlin, Fragments, and a shared ViewModel architecture.

This app allows users to set time intervals and receive audio cues at each interval. The timer continues functioning correctly across lifecycle events and when navigating between screens.

✨ Features

  - Set custom interval duration (in seconds)
  - Start, pause, and reset timer
  - Audio cue plays at each interval
  - Optional early “shift” sound trigger
  - Sound selection with persistent preferences
  - Continues interval timing when navigating away from the timer screen
  - Notification support while running in the background
  - Preserves state across configuration changes

🏗 Architecture

The app uses a shared SoundViewModel to coordinate state between fragments:

  - TimerFragment – Core timer logic and chronometer handling
  - SetIntervalFragment – Interval configuration
  - SoundOptionsFragment – Sound selection

SoundViewModel – Shared timer state and sound management

Key implementation details:

  - Chronometer + elapsedRealtime() for accurate timing
  - Coroutines for background interval scheduling
  - SoundPool for lightweight sound playback
  - SharedPreferences for saving sound choice
  - Navigation Component for fragment transitions

🧵 Background Behavior

When the user leaves the timer screen:

  - The UI chronometer stops
  - A coroutine continues interval sound playback
  - A notification is posted
  - State is restored when returning to the app

🛠 Tech Stack

  - Kotlin
  - Android Fragments
  - ViewModel (activity-scoped)
  - Data Binding
  - Coroutines
  - SoundPool
  - Notifications
  - SharedPreferences

📂 Project Structure
app/src/main/java/com.example.intervaltimer/
    MainActivity.kt
    TimerFragment.kt
    SetIntervalFragment.kt
    SoundOptionsFragment.kt
    SoundViewModel.kt
    Notifier.kt
    SoundManager.kt
