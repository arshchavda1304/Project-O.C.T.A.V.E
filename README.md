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
- **OTP & SOS Alerts:** Sends login verification codes and geofence SOS alerts via Resend (`RESEND_API_KEY`) or Gmail SMTP (`SMTP_EMAIL` / `SMTP_APP_PASSWORD`), routing SOS emails to `caregiverEmail`, `SOS_RECIPIENT_EMAIL`, or the fallback address.

---

## Architecture

| Service | Port | Command |
|---------|------|---------|
| Vite Frontend | 3001 | `npm run dev` |
| Backend Server (`otpServer.js`) | 4001 | `node otpServer.js` |
| Python TTS Server *(optional)* | 5005 | `npm run tts` |

---

© 2026 Project O.C.T.A.V.E. — North Eastern Regional Tele-Care Platform
