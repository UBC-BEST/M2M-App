# RehabFC — team context (paste this into your AI tool before coding)

## What we are building
RehabFC is a mobile app plus a wearable for people with multiple sclerosis who
have foot drop (weak ankle dorsiflexion, so toes catch the ground when walking).
Two motion sensors (IMUs), one on the foot and one on the shin, measure the ankle
angle and send it to the phone over Bluetooth.

The app is a seated soccer game:
- Lifting the toes charges a kick.
- Holding at the target builds power.
- Lowering slowly takes the shot. Dropping the foot fast gives a weak shot.

Every rep is logged so a physiotherapist can see progress.

## Status (Dec 2026)
- Hardware parts have not been chosen yet. **Software does not wait for hardware.**
  Until a sensor exists, the phone's tilt and fake CSV files stand in for the sensor.
- Code base: this repo (`UBC-BEST/M2M-App`), Flutter frontend. Work happens on
  branch `feature/dorsi-striker` (made from `staging`).
- Do not touch login/backend or the branch `james-email-passkey-auth`.

## Locked decisions (do not re-open)
- Flutter only (no Unity). Android first, iOS later.
- Offline: local profile with a nickname or code, never a real name. No accounts or cloud.
- One game mode: Training (lift / hold / lower).
- Calibration every session, each side separately: foot flat = 0%, best lift
  today = 100%. Target = 60% by default, hold 2 s.
- Main metric: hold time. Others: peak angle, lowering time, smoothness,
  fatigue within a session, left/right difference, sessions done vs planned.
- "Skip today" is always allowed and logged. No fail screens. Stopping is never penalised.
- Rest prompt if the last 5 reps' peak or hold < 80% of the first 5. Skippable.
- Check-in at start: "How tired are you?" 1–10. At end: "How did that feel?" 1–5.

## Sensor contract (the only thing hardware and software must agree on)
- BLE, Nordic UART service `6e400001-b5a3-f393-e0a9-e50e24dcca9e`
  (the old app already uses this; check its code for the exact notify characteristic).
- One text line per sample, about 50 per second: `t_ms,angle_deg\n`
  Example: `15320,12.4`

## Architecture
```
Phone tilt / Recorded CSV / BLE sensor  ->  AnkleInput  ->  RepDetector  ->  Game UI + RepLogger
                                               ^
                        CalibrationProfile (today's zero and max, per side)
                        DifficultyProfile  (all tunable thresholds, from JSON)
```
The game never talks to Bluetooth directly. It only reads `AnkleInput`.

```dart
// lib/features/game/input/
class AnkleSample { double timeMs; int side; double angleDeg; double velocityDps; double percent; }

abstract class AnkleInput {
  Stream<AnkleSample> get samples;
  bool get isConnected;
  String get sourceName;
  Future<void> start();
  Future<void> stop();
}
```
Implementations:
- `TiltAnkleInput`: phone pitch via `sensors_plus`. Used for development and demos.
- `RecordedAnkleInput`: plays a `t_ms,angle_deg` CSV file.
- `BleAnkleInput`: added later, when hardware exists.

## Rep detector (pure Dart, no Flutter imports, tested by replaying CSVs)
States:
- REST → LIFTING when percent > 0.15 and velocity > 0.
- LIFTING → HOLDING when percent is in [0.50, 0.70] and |velocity| < 10 deg/s.
- HOLDING → LOWERING when velocity < -5 or percent drops below the band.
- LOWERING → REST when percent < 0.10.

Outcome:
- Never reached the band = `missed`.
- Lowered faster than 60 deg/s = `weak`.
- Otherwise `clean`.

Smoothness = number of velocity sign changes during lift + lower.

Emits `RepEvent {index, side, tStartMs, peakPct, peakDeg, holdMs, lowerMs, smoothness, outcome}`.
All thresholds come from `assets/config/difficulty_default.json`.

## Data saved on the phone (folder per profile code)
- `raw_<sessionId>.csv`: timeMs,side,angleDeg,velocityDps,percent
- `reps_<sessionId>.csv`: sessionId,side,repIndex,tStartMs,peakPct,peakDeg,holdMs,lowerMs,smoothness,outcome
- `session_<sessionId>.json`: date, fatigue rating, calibration, reps, rests, skipped, felt rating, notes
- `profile.json`: profileCode, nickname, schedule, reminderTime

Rules:
- `sessionId` = `yyyyMMdd_HHmmss`.
- Never overwrite raw files.
- Export = zip + share sheet.

## Code conventions
- Flutter 3.5+, Material 3.
- Feature folders: `lib/features/game/{input,core,calibration,ui,data}`.
- One class per file, snake_case filenames.
- Already in the project: flutter_blue_plus, fl_chart, shared_preferences,
  flutter_secure_storage, permission_handler.
- Ask a lead before adding a package. Planned: flame, sensors_plus,
  flutter_local_notifications, path_provider, csv, share_plus.
- Accessibility:
  - Gameplay text ≥ 24 pt and tap targets ≥ 48 dp.
  - One main action per screen.
  - Contrast ≥ 4.5:1.
  - Never use red/green alone to carry meaning.

## Visual style
"Sunday league at golden hour". Colors:
- Pitch green #1F6B45, deep green #134A30
- Cream #FBF7EF, amber #F2A93B, clay #D9714E, sky #BFD9E6

Font: Manrope. Tagline: "Lift. Hold. Score."

Screens are in Figma. Build order: 9 Gameplay → 8 Calibration → 13 Summary → the rest.

## How we work
1. Pick a GitHub issue. Make a branch `feature/<issue#>-<short-name>` from `feature/dorsi-striker`.
2. Test on a real Android phone.
3. Open a pull request into `feature/dorsi-striker` with a 20-second screen recording.
4. A lead reviews within 48 h. One merge at a time.
