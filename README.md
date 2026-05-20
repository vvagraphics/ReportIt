# ReportIt 🏛️📍

ReportIt is a decentralized Civic Tech Progressive Web App (PWA) designed to empower citizens to report, track, and build accountability for municipal hazards (like potholes, broken sidewalks, and tripping hazards).

Too often, local infrastructure issues are ignored until a serious injury occurs. ReportIt creates a transparent, immutable public ledger of community complaints, equipping citizens with a verifiable paper trail for accountability or potential legal negligence claims.

## ✨ Core Features

- **Location-Based Reporting:** Seamlessly snap a photo and drop a precise pin on an interactive map using mobile GPS and PostGIS technology.
- **Immutable Paper Trail:** Tracks report frequency, timestamps, and community "confirmations" to mathematically demonstrate city notice and negligence over time.
- **Privacy-First Architecture:** Automatic EXIF metadata stripping from photos to protect user home addresses and completely anonymous guest submissions.
- **Anti-Spam Controls:** Device fingerprinting and rate-limiting to prevent vindictive duplicate spamming from the same user.
- **Automated Escalation System:** Scheduled database triggers that flag, track expiration dates, and automatically alert authorities when issues go ignored without a status update.
- **Offline Capability:** Store-and-forward mechanism allows users to file reports underground or in dead-zones, automatically syncing when connection returns.

## 🛠️ The Tech Stack

- **Frontend:** React (Vite) + Tailwind CSS v4 (High-speed UI framework)
- **Maps:** Mapbox GL / React Map GL (Interactive spatial rendering)
- **Backend & DB:** PostgreSQL + PostGIS extension (Native geographic coordinate queries)
- **Authentication & Storage:** Supabase (Secure asset hosting & secure database APIs)

## 🚀 Getting Started Locally

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed.

### Installation

1. Clone the repository:
   ```bash
   git clone [https://github.com/vvagraphics/ReportIt.git](https://github.com/vvagraphics/ReportIt.git)
   cd ReportIt
   ```
# ReportIt
