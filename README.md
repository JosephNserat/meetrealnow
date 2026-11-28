<p align="center">
  <img src="icon.png" width="120" alt="MeetRealNow app icon">
</p>

<h1 align="center">MeetRealNow</h1>

<p align="center">
  <b>Meet real people, in real life, in real time.</b><br>
  A location-based live dating app for iOS – built for spontaneous, real-world encounters instead of endless swiping.
</p>

<p align="center">
  🌐 <a href="https://meetrealnow.de">meetrealnow.de</a> &nbsp;·&nbsp; 📱 iOS (TestFlight, App Store launch in preparation) &nbsp;·&nbsp; 📍 Launch city: Munich
</p>

---

## The idea

Dating apps often lead to weeks of texting without ever meeting. MeetRealNow flips that around:
the app shows on a map **who nearby is open to meeting right now**. You send a request, the other person decides – and if they say yes, you meet right away.

**Core principles**
- **Live, not an archive:** only people actively using the app are visible.
- **Consent before contact:** no chat and no meeting without mutual agreement.
- **No ghosting:** requests are answered or expire after 30 minutes.
- **Minimal profiles:** first name, photo, intention – if you want to know more, talk.

## Features

| Area | Implementation |
|---|---|
| Live map | People within a selectable radius (5 m to 2 km), own marker with profile photo |
| Requests & matches | Request → accept/decline → match → chat; daily limit enforced server-side |
| Verification | 18+ confirmation, selfie with **on-device face detection** |
| Safety | Reporting (with email alert to the team), two-way blocking, safety tips |
| Privacy | "Approximate" mode: location is snapped to a ~450 m grid **before upload**; invisibility toggle; location automatically deleted after inactivity |
| Account | Sign-up with email confirmation, password reset, full in-app account deletion |
| Legal | Privacy policy, terms of use and imprint in app and on the website (GDPR) |

## Architecture

```mermaid
flowchart LR
  App["📱 iOS app<br/>React Native · Expo SDK 58"] -->|Auth, database, storage| SB[("Supabase<br/>Postgres + Row Level Security")]
  App -->|Face check in WebView<br/>MediaPipe, on-device| Web["🌐 meetrealnow.de<br/>Netlify"]
  SB -->|Transactional email| Resend["✉️ Resend<br/>(custom domain, DKIM/DMARC)"]
  SB -->|Trigger on new report| Resend
  SB -->|pg_cron: purge stale locations| SB
```

**Tech stack**
- **App:** React Native, Expo SDK 58, react-native-maps (Apple Maps), EAS Build & Submit
- **Backend:** Supabase (PostgreSQL, Auth, Storage); access control entirely via **Row Level Security**, `security definer` functions for blocking and daily limits, `pg_cron` and `pg_net` for background jobs and notifications
- **Face detection:** Google MediaPipe Face Detector, self-hosted, running locally in a WebView – photos never leave the device for this check
- **Website & email:** Netlify (HTTPS), custom domain, Resend (SMTP/API), ImprovMX (support forwarding)

## Privacy & security (highlights)

- In "approximate" mode the exact position is **never transmitted** – rounding happens on the device.
- Blocked users can no longer see each other; requests and messages are rejected **by the database**, not just hidden in the UI.
- Closing the app removes you from the map automatically within ~20 minutes.
- Selfies are stored in a private bucket, separate from public profile photos.
- Account deletion removes profile, photos, selfie, requests and messages completely.

## My role

Founder of MeetRealNow – responsible for **idea, product concept, UX, implementation, privacy/security concept and go-to-market**.
The technical implementation was **AI-assisted** (including Claude by Anthropic): I defined the requirements, made the architecture and security decisions, tested every feature on device, and drove the entire path to App Store submission myself (Apple Developer Program, domain, DNS, email infrastructure, legal texts).

## Status

- ✅ Working iOS app in TestFlight
- ✅ Website, legal texts and support address live
- 🔜 App Store submission, launch in Munich

---

<sub>The source code is private. Access on request via <a href="https://meetrealnow.de/support/">meetrealnow.de/support</a>.</sub>
