# TogethWell

**Make space for what matters.**

TogethWell is an iOS app that turns your goals, routines and priorities into a week you can actually live. You choose the life areas that matter to you, give each goal a real place on your calendar, and adjust without guilt when life changes.

<p>
  <img src="screenshots/01-welcome.png" width="200" alt="Welcome screen">
  <img src="screenshots/07-today.png" width="200" alt="Today screen">
  <img src="screenshots/09-priorities.png" width="200" alt="Priorities screen">
  <img src="screenshots/12-community.png" width="200" alt="Community screen">
</p>

## Demo

▶️ **[Watch the demo video](demo/TogethWell_Demo.mp4)** (88 seconds, screen recording of the working app)

## The problem

Students and young professionals juggle school, work and family. The things they care about, like exercise, cooking healthier or time with people they love, keep getting pushed to "later." In an original survey of 11 people, 8 said work, school or caregiving keeps them from following through.

## Features

- **Personalized onboarding:** pick your priorities, how structured your week should feel, a reminder tone, quiet hours and the kind of encouragement you want.
- **Today:** a daily mood check-in (Great, Okay, Tired, Stressed and more), your next session and today's progress.
- **Make time for…:** add a goal, a fixed commitment or a task. Choose a life area (Health, Learning, Relationships, Career, Personal, Community), how often and how long.
- **Calendar:** week and month views with your sessions, plus unscheduled goals that still need time this week.
- **Priorities:** everything you're making time for, filtered by life area and type, with weekly progress.
- **Session resources:** import a recipe from a link or attach files and photos to a session. Files are saved on the device.
- **Encouragement:** messages chosen for how you feel: encouragement, gratitude and reflection, or Bible verses (Berean Standard Bible, public domain). Content is stored in the app, not generated live by AI.
- **Journal:** free writing and a four-question evening reflection.
- **Community:** save event links from apps like SweatPals, Luma and Partiful and add them to your plan. Friends are sample data in this version.

## Screenshots

| | | |
|---|---|---|
| <img src="screenshots/01-welcome.png" width="220"> | <img src="screenshots/02-onboarding-plan.png" width="220"> | <img src="screenshots/03-onboarding-priorities.png" width="220"> |
| <img src="screenshots/04-onboarding-week-style.png" width="220"> | <img src="screenshots/05-onboarding-reminders.png" width="220"> | <img src="screenshots/06-onboarding-encouragement.png" width="220"> |
| <img src="screenshots/07-today.png" width="220"> | <img src="screenshots/08-make-time-for.png" width="220"> | <img src="screenshots/09-priorities.png" width="220"> |
| <img src="screenshots/10-life-area-detail.png" width="220"> | <img src="screenshots/11-evening-reflection.png" width="220"> | <img src="screenshots/12-community.png" width="220"> |

## How it was built

1. **Design:** every screen designed first in Figma.
2. **Build:** written in Swift and SwiftUI with Xcode.
3. **Feedback:** from my professor, friends and family, and my own daily use.
4. **Test and refine:** tested in the iPhone simulator and improved.

### Built with

- **Swift and SwiftUI** (iOS 17 or later), about 12,000 lines across 71 Swift files
- **XCTest:** 180 automated tests (in `TogethWell-code.zip`, folder `Tests`)
- **Saved on the device:** app data in local files; account passwords in the iOS Keychain
- **EventKit:** add sessions and events to Apple Calendar (nothing is added until you tap Add)
- **UserNotifications:** gentle reminders that respect quiet hours
- **WidgetKit:** "Verse of the day" and "Encouragement of the day" widgets (setup steps in `Widget/ADD-THE-WIDGET.md` inside the code zip)
- **Open-Meteo:** free weather forecast, no API key (attribution in `SOURCES.md` inside the code zip)

## Setup

1. Download **[TogethWell-code.zip](TogethWell-code.zip)** from this repository and double-click it to unzip.
2. Open `TogethWell/TogethWell.xcodeproj` in Xcode.
3. Choose an iPhone simulator at the top of the window.
4. Press **⌘R** (or the ▶︎ button) to build and run. Press **⌘U** to run the tests.

Create an account with any email on the sign-in screen. Apple and Google sign-in are coming soon.

## What's next

- Sign in with Apple and Google
- Firebase for accounts and cloud sync
- Real friends: share goals, invite each other to events, plan them together
- Work out together and see each other's progress
- Premium plan ($3.99/month): assisted replanning

## Author

Milenka Burgoa · COP2658, Miami Dade College, Fall 2026
