# Rhythm & Rolls ◝(ᵔᗜᵔ)◜

**A cycle-aware training log for the gym and Brazilian Jiu-Jitsu. ദ്ദി◝ ⩊ ◜.ᐟ**

Rhythm & Rolls is an Android app that tracks gym workouts and BJJ sessions alongside the menstrual cycle. Every workout is tagged with the cycle phase and day it happened on, so over time you can see *when* in your cycle you train best and plan your intensity around it.

<p align="center">
  <img src="screenshots/home.jpg" width="260" alt="Home screen with greeting, cycle phase and score chart"/>
  &nbsp;
  <img src="screenshots/dashboard.jpg" width="260" alt="Cycle phase card, streaks, score chart and today's plan"/>
  &nbsp;
  <img src="screenshots/lower_body.jpg" width="260" alt="Lower body exercise list with reps, kg and score"/>
</p>

---

## ꧁⎝ 𓆩༺✧༻𓆪 ⎠꧂ Features

### ☾ Cycle tracking
- Shows the **current phase** (Menstrual, Follicular, Ovulation, Luteal) and the **day of the cycle**, with a progress bar and a short tip for that phase.
- Phase lengths: Menstrual 5 days, Follicular 8, Ovulation 3, Luteal by default 12 (adjusts to the real cycle length).
- **Log Cycle** closes the current cycle and starts a new one from today.

### ˙𐃷˙ Workout logging
- A built-in exercise library, grouped into **Upper Body**, **Lower Body**, **Warm Up** and **Cardio**, each exercise tagged with its target muscle and an illustration.
- Enter **reps** and **kg** per exercise; the app calculates a score live:

  ```
  score = 0.6 × weight + 0.4 × reps
  ```
- **Swipe left** on an exercise to see its progress chart across the cycle.
- **Log Workout** saves every completed exercise with its date, cycle phase and cycle day.

### (ノ｀Д´)ノ彡┻━┻ BJJ
- **Log BJJ** records a BJJ session, scored from your current belt level.
- **Upgrade Belt** adds a stripe. The belt on screen follows the IBJJF progression: **white → blue → purple → brown → black**, with 4 stripes per belt.

### (￣^￣)ゞ Stats & insights
- **"My score this cycle"** chart: the daily score for every day of the cycle, with phases shown as colored backgrounds. Arrows move between past cycles.
- **Best Day**: the highest-scoring day of the cycle, with a dot in the color of its phase.
- **Streaks**: days in a row of training, plus separate counters for gym sessions and BJJ rolls.
- After a streak of more than 5 days, the app suggests taking tomorrow off to rest.

---

## 🛠 Tech stack

| | |
|---|---|
| Language | Java |
| Platform | Android (min SDK 24, target SDK 34) |
| UI | XML layouts, Material Components, RecyclerView |
| Charts | Custom `View` (`CycleScoreChartView`), no external chart library |
| Storage | Local CSV files in the app's internal storage |
| Build | Gradle (Kotlin DSL) |

## 📁 Project structure

```
app/src/main/
├── java/com/example/bloodstamina/
│   ├── MainActivity.java          # Home: cycle card, streaks, chart, belt, logging actions
│   ├── ExerciceActivity.java      # Exercise list by group, swipe for progress, log workout
│   ├── ExerciseAdapter.java       # RecyclerView adapter + score calculation
│   ├── Exercise.java              # Exercise model
│   ├── Menstrual_Cycle.java       # Cycle model: phase and day for a given date
│   ├── BJJ_Rolls.java             # BJJ level and session score
│   ├── StreakCalculator.java      # Gym and BJJ streaks from the workout log
│   ├── CsvReader.java             # Reading and writing all CSV data
│   ├── Workoutlog.java
│   └── charts/
│       └── CycleScoreChartView.java   # Custom cycle score chart
└── res/
    ├── raw/                       # Starting CSV data (see below)
    ├── layout/                    # Activities, list item, dialogs
    └── drawable/                  # Muscle illustrations, phase icons, mascot
```

## 💾 Data

All data stays on the device. When the app first runs, the starting CSV files in `res/raw/` are copied to internal storage, and from then on the app reads and writes those copies.

| File | Contents |
|---|---|
| `exercises.csv` | The exercise library: `name, group, muscle` |
| `exercises_score.csv` | Every logged exercise: `date, name, reps, weight, period, effectiveness, group, cycle_number, cycle_day` |
| `cycle_scores.csv` | Total score per day: `date, day_score, cycle, day_of_cycle, period` |
| `cycle.csv` | Cycles: `cycleid, starting_date, ending date, Menstrual, Follicular, Ovulation, Luteal` |
| `bjj_data.csv` | BJJ belt level per cycle: `lvl, cycle_id` |

To add your own exercises, add rows to `exercises.csv`, using an existing group (`Upper Body`, `Lower Body`, `Warm Up`, `Cardio`).

## 🚀 Getting started

1. Clone the repo:
   ```bash
   git clone https://github.com/EleniChristopoulou/Rhythm_n_Rolls.git
   ```
2. Open the folder in **Android Studio**.
3. Let Gradle sync.
4. Run the app on an emulator or an Android device (Android 7.0+).

Before the first run, you can set the start date of your current cycle in `app/src/main/res/raw/cycle.csv`.

## 🗺 Ideas for the future

- [ ] Set the cycle start date and length inside the app
- [ ] Export / back up data
- [ ] Insights per phase (e.g. average score by phase)
- [ ] Custom exercises from the UI

## 👩‍💻 Author

**Eleni Christopoulou**: [@EleniChristopoulou](https://github.com/EleniChristopoulou)

---

> *This app is a personal training log, not a medical tool.*
