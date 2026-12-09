# Project O.C.T.A.V.E.
### Optimized Care Through Assisted Virtual Empowerment for North East India

> A unified, offline-first, AI-powered healthcare portal serving patients, caregivers, and physicians across Assam, Manipur, Tripura, and Nagaland. Built with multilingual support in 5 North Eastern languages.

---

## Run Locally

**Prerequisites:** Node.js (v18+), Python 3 (optional, for local TTS server)

1. Install dependencies:
   ```bash
   npm install
   ```

2. Configure environment — copy `.env.example` to `.env` and fill in your credentials:
   ```env
   GEMINI_API_KEY=<your-gemini-api-key>
   OTP_SERVER_PORT=4001
   VITE_OTP_SERVER_URL=http://127.0.0.1:4001
   SMTP_EMAIL=<your-gmail@gmail.com>
   SMTP_APP_PASSWORD=<gmail-app-password>
   RESEND_API_KEY=<optional-resend-api-key>
   SOS_RECIPIENT_EMAIL=<caregiver-sos-alert-email>
   ```

3. Start the backend server (OTP, AI scenarios, face storage, and Wander Guard on port `4001`):
   ```bash
   node otpServer.js
   ```
   *(You can also run `npm run otp`.)*

4. In a second terminal, start the Vite frontend dev server (port `3001`):
   ```bash
   npm run dev
   ```

5. *(Optional)* Start the Python TTS server (port `5005`):
   ```bash
   npm run tts
   ```

---

## Key Backend Features (`otpServer.js`)

- **Gemini AI Integration (`gemini-3.8-flash`):** Powers dynamic multilingual home-safety scenario generation (`POST /api/ai/generate-scenario`) and predictive Wander Guard risk analysis (`POST /api/wander-guard/predict`) via `@google/genai` using `GEMINI_API_KEY`.
- **Local JSON Persistence (`server-data.json`):** Registered patient face records (`/api/patient-faces`) and Wander Guard safe-zone coordinates (`/api/wander-guard/home`) are automatically persisted to `./server-data.json` across server restarts. This file is ignored by Git in `.gitignore`.
- **OTP & SOS Alerts:** Sends login verification codes and geofence SOS alerts via Brevo HTTP API (`BREVO_API_KEY`), with Resend (`RESEND_API_KEY`) and Gmail SMTP (`SMTP_EMAIL` / `SMTP_APP_PASSWORD`) as fallbacks, routing SOS emails to `caregiverEmail`, `SOS_RECIPIENT_EMAIL`, or the fallback address.

---

## Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend — React + Vite + Tailwind CSS (Vercel / Port 3001)"]
        direction TB
        Auth["LoginScreen & RoleToggleBar<br/>Email OTP + Face-API Portal Guard"]
        Patient["Patient Portal<br/>Home-Safety Scenarios, Memory Gym, GPS Monitor"]
        Caregiver["Caretaker Portal<br/>Routine Sync, Safe-Zone Setup, Face Enrollment"]
        Doctor["Doctor Portal<br/>Physician EHR & Cognitive Analytics"]
        LocalState[("Browser localStorage<br/>Offline-First State")]
        Voice["TTS & Voice Layer<br/>Edge TTS / Bhashini / Web Speech"]
        Auth --> Patient & Caregiver & Doctor
        Patient & Caregiver & Doctor <--> LocalState
        Patient --> Voice
    end

    subgraph Backend["Backend API — Express in otpServer.js (Render / Port 4001)"]
        direction TB
        OtpAPI["Auth & Portal Switch<br/>/api/send-otp, /api/verify-otp<br/>/api/verify-portal-switch"]
        AiAPI["AI & Scoring Engine<br/>/api/ai/generate-scenario<br/>/api/score/calculate"]
        GuardAPI["Wander Guard & Face API<br/>/api/wander-guard/home, /sos, /predict<br/>/api/patient-faces"]
        Store[("server-data.json<br/>Face Descriptors & Home GPS")]
        GuardAPI <--> Store
    end

    subgraph External["External Services & Optional TTS"]
        direction TB
        Email["Email Delivery Chain<br/>1. Brevo HTTP API<br/>2. Resend  3. Gmail SMTP"]
        Gemini["Google Gemini AI<br/>gemini-3.8-flash (@google/genai)"]
        TTS["Python TTS Server (Optional)<br/>tts_server.py (Port 5005)"]
    end

    Auth -->|"HTTPS / REST"| OtpAPI
    Auth -->|"Face Check"| GuardAPI
    Patient -->|"Scenarios & Scoring"| AiAPI
    Patient & Caregiver -->|"GPS, SOS & Faces"| GuardAPI
    Voice -->|"Audio Synthesis"| TTS
    OtpAPI & GuardAPI -->|"OTP & SOS Alerts"| Email
    AiAPI & GuardAPI -->|"Scenario & Risk Analysis"| Gemini
```

| Service | Port | Command |
|---------|------|---------|
| Vite Frontend | 3001 | `npm run dev` |
| Backend Server (`otpServer.js`) | 4001 | `node otpServer.js` |
| Python TTS Server *(optional)* | 5005 | `npm run tts` |

---

© 2026 Project O.C.T.A.V.E. — North Eastern Regional Tele-Care Platform
