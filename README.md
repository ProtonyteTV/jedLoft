# jedLoft 🐦

**A simple and private loft manager for pigeon fanciers.**

---

<p align="center">
  <img src="https://img.shields.io/badge/Swift-5.0+-FF6F00?logo=swift&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-iOS%2015+-lightgrey?logo=apple&logoColor=white" />
  <img src="https://img.shields.io/badge/Framework-SwiftUI-blueviolet" />
  <img src="https://img.shields.io/badge/Architecture-MVVM-informational" />
  <img src="https://img.shields.io/badge/Data-JSON%20Local%20Storage-success" />
  <img src="https://img.shields.io/badge/Offline-First-important" />
  <img src="https://img.shields.io/badge/Release-27.0-green" />
  <img src="https://img.shields.io/badge/Proprietary-Closed%20Source-red" />
</p>

---

## About The Project

jedLoft is a simple iOS app for pigeon hobbyists to manage their flock. You can create profiles for your pigeons, log flight times, track breeding pairs, and keep all your data safe and offline on your device.

The interface shares its look with [jedToolKit](https://jedplatforms.vercel.app): rounded cards, expanded-width titles, and an animated welcome screen.

---

## Core Features

* **Flock Management**  
  Create profiles for each pigeon including name, ring ID, breed, color, status, and photo.

* **Flight Tracking**  
  Log flights with release and arrival times, and see calculated flight duration and averages. Flights are validated (arrival must be after release), and each bird gets an efficiency score once it has two or more valid flights.

* **jedBreed – Breeding Module**  
  Manage pairs, track eggs, predict hatch dates, and automatically create profiles for new birds with pedigree info.

* **Pedigree Charts**  
  Visualize up to three generations of pigeon lineage.

* **jedAccount**  
  A local profile with your name and photo, shown in Settings and on the welcome screen. Nothing is sent to a server.

* **Data Backup & Restore**  
  Export and import JSON backups for all your data, including reminders.

* **Reminders**  
  Notifications for flight training and feeding time.

* **Customization**  
  * **App Theme**: System, Light, or Dark, with a smooth cross-fade when you switch.
  * **Accent Color**: pick a color for the whole app, or turn on Multicolor Mode for a different color per icon.
  * **Offline Mode**: a global switch for network access.

* **Software Update & What's New**  
  Check for new releases from inside the app, and see what changed after you update.

---

## Screens

| Screen | Notes |
| --- | --- |
| **Welcome** | Animated launch screen with a step checklist and a personal greeting for returning users. |
| **Settings** | Card-based layout for account, preferences, general options, and app info. |
| **App Theme / Accent Color** | Live previews of your selection across the app. |
| **Developers** | The team behind jedLoft, with a short bio for each member (you're listed too). |
| **Privacy Policy** | Plain-language summary of what jedLoft does and doesn't collect. |
| **About** | Features, version info, and links. |

---

## Privacy

jedLoft is offline-first. It has no analytics, no accounts on a server, and no tracking. Everything you enter stays on your device.

The only optional network use is location lookup, which suggests a place name when you log a flight. Your location is never stored or tracked. See the in-app Privacy Policy for details.

---

## Technology Stack

* **Language**: Swift  
* **Framework**: SwiftUI  
* **Platform**: iOS 15+ (iPhone & iPod touch)  
* **Architecture**: MVVM-inspired  
* **Data Storage**: Local, JSON-encoded data stored on the device  
* **UIKit Integration**: `UIViewControllerRepresentable` and UIKit APIs for photo picking and system features (haptics, navigation bar styling, window tinting)  

---

## The Team

* **Kyle L.** - Founder & Lead Developer  
* **Michael Jones S.** - Lead Backend Developer  
* **Mark A.** - Head of UI/UX  
* **Zack M.** - Head of Privacy & Policy  
* **Benjie D.** - Lead Release Manager  
* **Miggy R.** - Head of GitHub & Web  
* **Lorince Mac B.** - Lead Documentation Writer  
* **Pokyo** - Lead QA Tester  
* **jed** - Honorary Inspiration  

---

### © 2026 jedPlatforms. All Rights Reserved.

**Notice of Proprietary Rights**  
jedLoft is proprietary software. All rights remain with jedPlatforms. The app is for personal use only — do not copy, redistribute, or modify without permission. 💡
