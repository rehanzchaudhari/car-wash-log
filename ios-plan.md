# Car Wash Log for iPhone: build plan

This is the brief for building a native iPhone version of the Car Wash Log web app
in this repository (`index.html`). It is written for a Claude Code session running on
the owner's Mac, where Xcode is installed.

## Who it's for and how to work

- The owner is a college student who has **never used Xcode**. They want to learn how
  an iOS app is built, so explain each step that needs them in plain words, one at a
  time, and briefly say what each part of the project is for (the app's entry point,
  the screens, the data model) as you create it.
- It runs only on the owner's own iPhone. It won't be published to the App Store.
- They may only try it for a few days. Aim for a solid, working first version, not
  every possible feature.
- Do everything you can yourself: create the project, write the code, build with
  `xcodebuild`, and run it in the iOS Simulator (take screenshots to check the
  screens). Only stop for steps that need the owner's hands or accounts.
- Before installing anything on the Mac (Homebrew packages, tools), ask first and say
  how to remove it later.

## Signing: free Apple ID ("Personal Team")

- The owner has no paid Apple Developer account. Use a free Personal Team.
- What that means: the app must be reinstalled from Xcode every **7 days**. Reinstalling
  over it keeps its data. Free teams can't use iCloud/CloudKit, Sign in with Apple, or
  push notifications. Don't add those capabilities, or signing will fail.
- Steps that need the owner (guide them when you reach each one):
  1. Xcode → Settings → Accounts → add their Apple ID.
  2. Pick their Personal Team under Signing & Capabilities, with a unique bundle ID
     such as `com.<theirname>.carwashlog`.
  3. Connect the iPhone by cable, tap **Trust** on the phone, and turn on
     Settings → Privacy & Security → **Developer Mode** (the phone restarts).
  4. After the first install, approve the app in Settings → General →
     VPN & Device Management.

## Battery: a top priority

The owner said battery efficiency is a major factor. Rules:

- **No background work.** No Background App Refresh, background tasks, location
  tracking, timers or polling. The app does nothing when it isn't open.
- **Weather is fetched only when the garage screen opens**, at most once an hour
  (cache the response with its time). Location is asked for once, by the owner
  choosing a city or tapping "Use my location". Use a one-time location request
  (`CLLocationManager.requestLocation`), never continuous updates. Store the
  rounded coordinates.
- **Reminders use local notifications** scheduled when a wash is saved (one pending
  notification per car, for its next due date). Nothing runs in between.
- **Text recognition (Vision) runs only when the owner picks a screenshot**, off the
  main thread, and stops when done.
- **Photos are downsized before saving** (longest side about 1400 px, JPEG about 0.8).
  Load list thumbnails at thumbnail size, not full size.
- No endless animations, no auto-playing video, no continuous haptics. Support Dark
  Mode, which saves power on OLED screens.
- Afterwards, check the build briefly with Instruments' Energy Log or Xcode's Energy
  gauge, and tell the owner what you found.

## Tech choices

- **SwiftUI** for the screens, **SwiftData** for storage (on-device), **Vision**
  (`VNRecognizeTextRequest`, accurate level) for reading screenshots, **PhotosUI**
  (`PhotosPicker`) for photos and screenshots, **UserNotifications** for reminders.
- Target the newest iOS the owner's Xcode supports, on iPhone only. Ask them which
  iOS version their phone is on.
- Shape the data model so it could later sync with iCloud if the owner ever gets a
  paid account: give every property a default value or make it optional, use no
  unique constraints, and make relationships optional.
- Creating the Xcode project: Xcode's "New Project" is a window you can't click. Either
  generate the project with XcodeGen (ask before installing it with Homebrew), or
  write a minimal `.xcodeproj` yourself. Check that it opens in Xcode and builds.
- Put the iOS project in an `ios/` folder of this repo, unless the owner prefers a
  separate repo. The repo is public, so commit no personal data.

## First version: what the web app does today

Read `index.html` for the exact behavior and wording. Match it, adapted to iOS look
and feel (NavigationStack, sheets, swipe to delete, a large-title garage list).

1. **Garage**: list of cars with photo (or a tinted car icon), wash count, "every
   ~N days" once learned, and a pill: "Never washed", "Washed 5 days ago", or
   "Due · Washed 12 days ago". Add, edit (name, photo, color) and delete cars.
2. **Car page**: big photo, stats (total, this year, last wash), type mix ("5
   automatic · 3 self-serve"), wash-rhythm card, and the wash history list.
3. **Wash entry**: date, **type** (Automatic / Self-serve / Hand wash, segmented
   control, optional; a new wash starts with the type used last for that car), note
   with **quick-add chips** (phrases used in 2+ notes first, then defaults: Exterior,
   Interior, Touchless, Wax, Tire shine, Vacuum, Bug & tar removal), optional photo.
   Edit and delete.
4. **Wash rhythm**: median of the gaps between the last up to 8 distinct wash dates,
   clamped to 3–60 days, once there are 3+ washes. Default 21 days before that.
   Shows the next due date or how many days overdue.
5. **Wash Weather**: free Open-Meteo API, no key:
   `https://api.open-meteo.com/v1/forecast?latitude=..&longitude=..&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,precipitation_sum,snowfall_sum&timezone=auto&past_days=2&forecast_days=8`
   (add `&temperature_unit=fahrenheit` for US locales). City search:
   `https://geocoding-api.open-meteo.com/v1/search?count=6&language=en&name=..`.
   A day is good when it is dry (rain chance under 50%, under 2 mm, no snow or
   storm), the high is above freezing (34°F / 1°C), and the next day is also dry.
   Show a verdict ("Great day to wash today", "Tomorrow looks better", "Wait until
   Saturday", "Tough week for washing"), a 7-day strip, and a road-salt tip if it
   snowed in the last 2 days.
6. **Fill in from a screenshot**: the owner's car wash app is Autowash. Its "My Usage
   History" screen lists rows like this (owner's data replaced with samples):

   ```
   Self-Serve (15 min)            8/21/2026
   Main St Center                 9:44 AM
   2022 HONDA CIVIC
   Incredible Wash with Graphene  8/17/2026
   Main St Center                 2:24 PM
   2021 TOYOTA RAV4
   Self-Serve (5 min)             8/14/2026
   Main St Center                 10:21 AM
   2022 HONDA CIVIC
   Self-Serve (15 min)            8/14/2026
   Main St Center                 10:06 AM
   2022 HONDA CIVIC
   ```

   Rules, as implemented in `parseWashText` and `mergeSameDay` in `index.html`:
   - A row starts with the line that has the wash name and the date. The next lines
     are the location (with the time) and the vehicle (`YEAR MAKE MODEL`). Vision
     returns text in blocks with positions, so group by row using the bounding boxes.
   - Type: "Self-Serve" → Self-serve. Other wash names (like "Incredible Wash with
     Graphene") → Automatic. "Hand wash"/"detail" → Hand wash.
   - The vehicle text goes to the garage car whose name matches, comparing letters and
     digits only and ignoring the year ("2022 HONDA CR V" matches "2022 Honda CRV").
   - **Same car, same day = one wash.** The owner's self-serve visits often include a
     short bonus session (like 5 min) that day. Fold it into the main wash, with the
     note "Main St Center · Self-Serve (15 min) + 5 min bonus".
   - Skip washes already logged for that car on that date.
   - One wash found: fill in the form for review. Several: show a checklist (checked
     when the car is in the garage and the wash isn't already logged) and a
     "Log N Washes" button.
   - It also handles receipts with a total price, and dates like "Dec 14, 2026",
     "12/9/2026" or "2026-12-09".
   - Write unit tests for the parser with the sample above and a receipt.

## After the first version (only if the owner wants more)

- **Share from Photos**: a Share Extension so a screenshot can be logged with
  Share → Car Wash Log. It needs an App Group to reach the app's data. Check whether
  the Personal Team can sign it. If not, explain and skip it.
- A Home Screen widget: days since last wash and the next good wash day. It also needs
  an App Group. Use a timeline that refreshes about twice a day, never more often.
- Moving data over from the web app: the web app would need an export button first.
  The owner hasn't asked for this yet.

## Done looks like

The app builds without warnings that matter, the main screens work in the Simulator
(screenshots checked), parser tests pass, and the owner has installed it on their
iPhone with your step-by-step help. Commit the work to the repo with clear messages.
