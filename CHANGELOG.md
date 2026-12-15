# Changelog

All notable changes to this project will be documented in this file.
This project follows Semantic Versioning.

# Unreleased


## 1.6.0 - 2026-12-15

- A gentle nudge if you've been away for a few days, then quiet
- Navigation and status bar icons now follow the app's theme
- Bug fixes and improvements

## 1.5.1 - 2026-12-11

- A quick tip shows how to swipe a check-in away to delete it, and every delete can now be undone
- A precise log can no longer be saved at a time later today
- Reminders no longer make the app freeze when they fire in the background
- Archive buttons now show the archive icon
- Bug fixes and improvements

## 1.5.0 - 2026-12-08

- Notifications now use the app's language
- Times are shown the way your language writes them, the same on every screen
- Back in the board creator now goes to the previous step
- Bug fixes and improvements

## 1.4.2 - 2026-12-05

- Reminders ring again after your phone restarts
- Checking in from a reminder works even when the app was closed, and each reminder opens its own habit
- The boards list widget's "+" works again after the app was closed in the background
- Bug fixes and improvements

## 1.4.1 - 2026-12-01

- Language now has its own screen in Settings, so it's easier to find and pick the one you want
- Buying the developer a coffee is more reliable
- Bug fixes and improvements

## 1.4.0 - 2026-11-27

- Export and import no longer crash after you rotate the screen or come back to the app
- In landscape, screens no longer sit under the navigation buttons
- Bug fixes and improvements

## 1.3.1 - 2026-11-26

- Importing a file the app can't read no longer makes it crash on every launch: your habits stay as they were
- A failed import now tells you why, and lets you send us the file so we can help
- Bug fixes and improvements

## 1.3.0 - 2026-11-19

- New single board widget: pin the habit that matters most and log it with one tap, without opening the app
- Bug fixes and improvements.

## 1.2.1 - 2026-11-17

- Logging a past day no longer saves it to the day before in some time zones
- The precise log date picker no longer blocks later days after you pick a past date
- Bug fixes and improveme

## 1.2.0 - 2026-10-28

- Tablet support: on wide landscape screens, Home boards and Settings open side by side, with a draggable divider and a navigation rail instead of the bottom bar
- Archiving a board is more reliable
- Boards can't be tapped by accident while reordering
- Smoother decimal entry in precise log
- Improved TalkBack descriptions

## 1.1.1 - 2026-10-12

• Internal fixes

## 1.1.0 - 2026-10-12

- New account card in Settings with your Google profile and cloud sync
- More reliable cloud sync that tells you when an upload fails
- M Archiving or restoring a board now syncs correctly
- M Removed the "New update available" popup
- M New way to support Habitsss with a coffee
- M Fixed cut-off buttons in the feedback dialog
- M Bug fixes and improvements

## 1.0.0 - 2026-09-30

This is the biggest Habitsss release so far, bringing a complete visual refresh, internationalization support, improved onboarding, better navigation, and many quality-of-life improvements across the app.

### ✨ New Design

* Adopted Material 3 Expressive throughout the app
* Refreshed home screen, settings, buttons, loading states, and animations
* Improved visual consistency across all screens
* New expressive transitions and shape morph animations

### 🌍 Internationalization

* Habitsss is now available in 13 languages:

  * Arabic
  * German
  * Spanish
  * French
  * Hindi
  * Indonesian
  * Italian
  * Japanese
  * Korean
  * Portuguese (Brazil)
  * Russian
  * Turkish
  * English
* Added an in-app language selector
* Improved localization across the entire app
* Fixed locale-specific statistics formatting issues

### 🚀 Improved User Experience

* Simplified onboarding flow
* Improved navigation behavior when creating habits and boards
* Added better empty states throughout the app
* Improved reminders experience
* More consistent loading indicators and screen layouts

### 📊 Statistics Improvements

* Fixed statistics displaying incorrect values in some languages
* Improved date, number, and time formatting
* Better handling of units and localized content

### ⭐ Feedback & Community

* Native Google Play In-App Review support
* Added direct access to the Habitsss Discord community
* Improved feedback collection experience

### ❤️ Support Habitsss

* Added optional "Support Habitsss" tips through Google Play Billing
* Added quick access to rate the app on Google Play

### 🛠️ Under the Hood

* Large localization and translation infrastructure overhaul
* Improved Play Store listing generation and localization workflow
* Better analytics and language usage tracking
* Numerous bug fixes, performance improvements, and internal refactoring

Thank you to everyone using Habitsss and helping shape the project. Version 1.0 is an important milestone, and there's much more planned ahead.


# 0.7.x - NFC Support

## 0.7.8 - 2026-09-20

### What's new

- Daily and weekly reminders: set habit reminders that repeat every day or every week.
- Skip onboarding: jump straight to creating your first board.

### Fixes

- Save and Delete buttons in the reminder sheet no longer get cut off with large text, in landscape, on small screens, or when the keyboard is open.
- Under-the-hood improvements.

## 0.7.7 - 2026-09-04

### What's New

- **Log a custom amount from your notification** — reminder notifications now have a "Custom amount" button, so you can log exactly how much you did without opening the app

### Fixes

- Tapping an nfc notification now opens that board's detail screen instead of doing nothing.

## 0.7.6 - 2026-08-18

### Changes

- You can now switch board styles right from the home screen — no need to dig into settings

### Fixes

- Fixed reminder buttons ("Save"/"Delete") not showing on some devices with larger font sizes
- Fixed board reminders that could fail to fire after the app was closed

## 0.7.5 - 2026-07-29

### Changes

- Fix: if device does not support NFC, don't show nfc buton in settings screen

## 0.7.4 - 2026-07-23

### Changes

- **Landscape Mode:** You can now use the app in landscape orientation. This was a popular request from our community!
- **Upgraded Feedback System:** We've updated our feedback system (powered by Fedo) to improve how we collect and act on your suggestions.

💡 Have a suggestion?
Go to `Settings` → `Feedbacks` and let us know what you'd like to see next. Landscape mode came from feedback like yours — we'd love to hear your ideas!

check out [fedo](https://getfedo.com/) project

## 0.7.3 - 2026-07-08

### Changes

- Added feedback system to suggest improvments, report bugs & vote for other feedbacks. To access it, go to **settings** -> **feedbacks**

## 0.7.2 - 2026-06-12

### Changes

- Bring back monthly switcher board view screen
- Your nfc cards now sync with cloud

## 0.7.1 - 2026-05-24

- fix: crash when going back to 2025 in current vs previous month chart


## 0.7.0 - 2026-05-12

### What's new

- NFC Support
    - **Tap to log:** tap a paired NFC card to instantly log to its board
    - **Card management:** create, name, and pair cards to boards from Settings
    - **Reassign cards:** already paired a card? You can reassign it to a different board
    - **Disabled card handling:** tapping a disabled card shows a notification instead of logging silently
    - **NFC permission handling:** the app will ask for the necessary permissions when you set up your first card


# 0.6.x - Publishing on Github Releases

## 0.6.4 - 2026-05-01

### 🔧 Updates

- The "Bring Back" button on the archived boards screen has been renamed to "Restore".
- Google sign-in functionality is now available again.

## 0.6.3 - 2026-03-20

### 🔧 Updates

- **Board View**: 
    - Added total check-in`s for each day
    - Animate check-in deletion

### 🐛 Bug Fixes

- **Analytics** stats where showing data for previous month not currently selected month
- Fix crash during onboarding when saving board for the first time

## 0.6.2 - 2026-03-12

### ✨ New

- App Review: Added custom app review dialog to receive user feedback and listen to any complains 

### 🔧 Updates

- **BoardView Screen**: removed monthly switcher 


## 0.6.1 - 2026-03-03

### ✨ New

- Show `app update` dialog in home screen


### 🐛 Bug Fixes

- Fix: home screen boards does not auto-reload after importing data


## 0.6.0 - 2026-02-23

### 🔄 Updated

- Improved settings screen UI
- Internal Changes


### 🛠 Fixed

- HomeScreen error handling: reset loading state when error occur.


# 0.5.x – Architecture Refinement & UX Polish (Mid–Late 2025)

## [0.5.3] - 2025-08-17
This release focused on architecture cleanup and improving check-in UX.

### ✨ Added

- Swipe to delete check-ins
- Tap check-ins to edit
- Show today’s log amount on board cards
- Haptic feedback when saving logs

### 🔄 Improved

- Moved insights & stats into dedicated Analytics screen
- Improved month switcher in Analytics
- Refined board layout and UI responsiveness

### 🧱 Internal

- Major module restructuring for improved scalability
- Refactored dependency injection container
- Moved analytics & error logging into services layer
- Cleaned feature module organization
- Improved module documentation

### 🛠 Fixed

- Add Widget button in settings was not responding


## [0.5.2] – 2025-07-13

Release Focus: Sync refinement and subscription system cleanup.

### 🔄 Improved

- Manual cloud sync button (feature-flag controlled)
- Cleaned unused remote config keys
- Removed legacy subscription tier code
- Improved import behavior (update change date on import)

### 🛠 Fixed

- Cloud sync reliability issues
- Onboarding “Create First Board” button
- Removed unnecessary back button in step-by-step onboarding


## [0.5.1] – 2025-06-14

### ✨ Added

- Grid or list layout for boards
- Notification-based board check-in button

### 🛠 Fixed

- Crash when opening app from notification

## [0.5.0] – 2025-06-10

Release Focus: Reminders and remote configuration control.

### ✨ Added

- Board reminders system
- Remote-config based feature toggling
- Top app bar notification indicator

## 🔄 Improved

- Simplified statistics (available to all users)
- CI workflow optimization

## 🛠 Fixed

- Gesture issues in drag mode
- Bottom sheet dismissal behavior

***

# 0.4.x – Onboarding & Subscription Refinement

## [0.4.1]

- Migrated to libs.versions.toml dependency management
- Expanded onboarding flow with guided questions
- Added configuration service screen


## [0.4.0]

### Major Features:

- Step-by-step board creation
- Manual data sync (controlled visibility)
- Improved paywall experience
- Refactored authentication & subscription data layers

Result: First subscription conversion after onboarding improvements.

***

# 0.3.x – Widgets, Cloud Backup & Advanced Analytics

This phase focused on power-user features and system integration.

## Major Additions

- Home screen widgets (with auto-refresh worker)
- Google sign-in
- Cloud backup & restore
- In-app feature requests (Canny integration)
- Analytics screen
- Theme customization (including AMOLED mode)
- End-of-day reminders
- Advanced heatmap improvements
- Board ordering & customization

## Stability Improvements

- Multiple reminder scheduling fixes (Android 12+ compatibility)
- Crash fixes related to workers and DI initialization
- Navigation and month-handling corrections
- Widget interaction refinements

This phase significantly improved reliability and expanded ecosystem integration.

***

# 0.2.x – Monetization, Remote Config & User Feedback Loop

This stage marked the transition from prototype to monetized product.

## Key Additions

- Subscription system (RevenueCat & BillingClient)
- Paywall implementation
- Firebase anonymous authentication
- Remote configuration system
- Habit archiving
- Haptic feedback interactions
- Habit descriptions & minimum quantity tracking

## Iteration Based on Feedback

- UI refinements for heatmap & paywall clarity
- Improved analytics instrumentation
- Subscription eligibility logic
- Focus and keyboard handling fixes across devices

This phase introduced real user segmentation, feature flagging, and subscription experimentation.

***

# 0.1.x – Initial Launch & Core Foundation

## Initial Release (0.1.0)

- Onboarding flow
- Habit creation & editing
- Precise logging
- Settings
- Feature request integration

## Early Improvements

- Monthly & weekly progress charts
- Firebase analytics integration
- Paywall & subscription setup
- Data migration fixes
- JSON import/export support

This phase established the core product and architecture foundation.
