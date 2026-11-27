<div align="center">

<img src="img/OneURL_squircle.png" width="112" alt="OneURL" />

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/badges/title-dark.svg" />
    <img src="assets/badges/title-light.svg" alt="OneURL" />
  </picture>
</h1>

<a href="#overview"><img src="assets/badges/badge-oneui.svg" alt="Samsung One UI Design" /></a>
<a href="#how-every-feature-works"><img src="assets/badges/badge-android.svg" alt="Android Native" /></a>
<a href="#tech-stack"><img src="assets/badges/badge-kotlin.svg" alt="Kotlin 2.x" /></a>
<a href="#how-every-feature-works"><img src="assets/badges/badge-safety.svg" alt="URLhaus Threat Scan" /></a>
<a href="LICENSE"><img src="assets/badges/badge-license.svg" alt="Apache 2.0 License" /></a>

</div>

<br />

<img src="assets/banner-showcase.png" alt="OneURL One UI showcase across Home, Add URL and QR Code screens" width="100%" />

<br />

## Overview

**OneURL** is an open-source native Android URL shortener and high-resolution QR code generator crafted with **Samsung One UI design geometry** and smooth one-handed ergonomics.

Built in modern **Kotlin 2.x** with Jetpack components and an offline-first **Room** database, it lets you shorten links across **20+ URL shortening engines**, validate custom branded aliases, check URLs against live **URLhaus malware threat intelligence**, customize vector-crisp QR codes, and back up your entire link library locally as JSON.

<br />

<img src="assets/banner-overview.png" alt="OneURL providers and link details overview" width="100%" />

---

## Highlights

<table>
<tr>
<td width="33%" valign="top">

### 20+ Link Engines
- Switch cleanly between `da.gd`, `tinyurl.com`, `is.gd`, `v.gd`, `spoo.me`, `t.ly`, and more
- Real-time custom alias length and character validation
- Instant retry or provider swap if any service hits rate limits

</td>
<td width="33%" valign="top">

### Security & QR Engine
- Automated **URLhaus** threat database check before opening or sharing
- Customizable high-DPI QR codes with frame, tint, and center icon options
- Direct Android Share Sheet and gallery PNG export

</td>
<td width="33%" valign="top">

### One UI & Local Privacy
- Collapsing One UI action bars, rounded `26dp` cards, and dark theme parity
- Local Room SQLite history with search, favorites, and auto-clipboard copy
- Full JSON import/export backup and EncryptedSharedPreferences API key storage

</td>
</tr>
</table>

---

## Status Legend

| Badge | Meaning |
| :--- | :--- |
| <img src="assets/badges/status-working.svg" alt="Working" /> | Fully implemented and active client-side across all Android 8–16+ devices. |
| <img src="assets/badges/status-os-blocked.svg" alt="OS Limited" /> | Depends on external provider API uptime, custom user keys, or clipboard focus rules. |

---

## How Every Feature Works

| Feature | Status | Implementation Architecture |
| :--- | :---: | :--- |
| **Multi-Provider Shortener Client** | <img src="assets/badges/status-working.svg" alt="Working" /> | Decoupled `ShortURLProvider` registry routes async HTTP calls cleanly through `VolleyQueue` with per-provider retry and rate-limit error parsing. |
| **Custom Branded Alias Validation** | <img src="assets/badges/status-working.svg" alt="Working" /> | Reads each provider's `AliasConfig` rules (allowed characters, min/max length) locally before sending any network request. |
| **URLhaus Threat Assessment** | <img src="assets/badges/status-working.svg" alt="Working" /> | Queries abuse.ch URLhaus threat feeds asynchronously and warns users before opening or sharing flagged phishing/malware destinations. |
| **High-Res QR Code Generator** | <img src="assets/badges/status-working.svg" alt="Working" /> | Synthesizes crisp bitmap/vector QR matrices with configurable sizing, border frames, foreground/background colors, and optional center logo badges. |
| **Offline Room History & Favorites** | <img src="assets/badges/status-working.svg" alt="Working" /> | Stores all shortened URLs, original URLs, descriptions, timestamps, and star states in a local encrypted-ready Room SQLite database. |
| **JSON Database Backup & Restore** | <img src="assets/badges/status-working.svg" alt="Working" /> | Serializes history records safely via Kotlin Serialization so users can migrate databases across phones without cloud accounts. |
| **Encrypted T.LY API Key Storage** | <img src="assets/badges/status-os-blocked.svg" alt="OS Limited" /> | Keys for private providers like `t.ly` are stored via Android Keystore (`EncryptedSharedPreferences`), and require the user's own API token for private analytics. |

---

## Tech Stack

- **Language & Build**: Kotlin 2.x, Gradle Kotlin DSL, Baseline Profiles for fast cold start
- **UI Architecture**: Samsung One UI Design components, Material 3 color harmony, Collapsing AppBar & One-Handed Reachability
- **Data & Security**: Room Persistence Library, AndroidX Security Crypto, Volley HTTP Client, ZXing QR Matrix Engine, Kotlin Serialization

---

## Setup and Installation

1. Download **`app-release.apk`** from the [Latest Release](https://github.com/smartworldarafath/OneUI_URL/releases/latest) (`v1.7.6`).
2. Or clone the repository and build locally with Android Studio / `./gradlew assembleRelease` (never commit personal keystores or `secrets.properties`).
