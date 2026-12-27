<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/banner-light.svg">
    <img alt="AI Hospital Management. Three roles, one record, and AI summaries of lab reports." src="docs/media/banner-light.svg" width="880">
  </picture>
</p>

<p align="center">
  A hospital management web app with separate workspaces for patients, doctors and administrators. Patients book appointments and upload reports, doctors write prescriptions and read a Gemini-written summary of each report, and admins see billing, users and system health.
</p>

<p align="center">
  <a href="https://ai-powered-hospital-management-syst.vercel.app/"><strong>Open the app</strong></a> ·
  <a href="https://github.com/SamisDone/MediHub-Report">Project report</a> ·
  <a href="#run-it-locally">Run it locally</a>
</p>

<p align="center">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-15181c?style=flat-square">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-15181c?style=flat-square">
  <img alt="Vite 7" src="https://img.shields.io/badge/Vite-7-15181c?style=flat-square">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore-15181c?style=flat-square">
  <img alt="Gemini" src="https://img.shields.io/badge/AI-Gemini%202.5-15803d?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-15181c?style=flat-square"></a>
</p>

<p align="center">
  <img alt="The doctor's AI Report Summary page. On the left, a patient's uploaded ESR lab report. On the right, the AI summary: key findings, the ESR result of 18 mm/hr against a reference range of 0 to 20, and a note that no further action is recommended by the report." src="docs/media/ai-summary.webp" width="880">
</p>

This was built as a university course project. The interface is branded as National Hospital Chittagong for the project; it is not an official system of that hospital. The full write-up, with requirements, architecture, design diagrams and testing, is in [MediHub-Report](https://github.com/SamisDone/MediHub-Report).

## Contents

- [What each role can do](#what-each-role-can-do)
- [How the AI summary works](#how-the-ai-summary-works)
- [Architecture](#architecture)
- [Run it locally](#run-it-locally)
- [Project structure](#project-structure)

## What each role can do

Everyone signs up with email and password, verifies their email, and lands on the dashboard for their role. Routes for the other roles are closed to them.

**Patient**

- Search doctors and book an open appointment slot, which nobody else can then take
- See upcoming and past appointments
- Read prescriptions, including the medicines and tests a doctor ordered
- Book diagnostic tests from a catalogue
- Upload medical records and get an AI summary of a report
- See bills and download each invoice as a PDF

**Doctor** (a new doctor account works once an admin activates it)

- Work through the day's patient queue: start, complete or cancel each appointment
- Set availability and publish consultation slots
- Write prescriptions with several medicines (dosage, frequency, duration) and tests; each one is signed with the doctor's name
- Open any of a patient's uploaded reports with its AI summary

**Admin**

- Dashboard with patients, revenue, outstanding bills and the week's appointments
- Billing across the whole hospital, with paid and unpaid filters
- User management for roles and account status
- Analytics, exportable as a PDF report
- A system status page

<p align="center">
  <img alt="The admin dashboard: total patients, total revenue, outstanding bills and today's appointments, a weekly appointments bar chart, an uptime gauge and system alerts." src="docs/media/admin-dashboard.webp" width="880">
</p>

## How the AI summary works

1. A patient uploads a report (an image or PDF). The file goes to Supabase Storage and its record to Firestore.
2. When the patient or their doctor opens the report, the app sends it to Google Gemini and asks for a short summary: key findings, results against their reference ranges, and any recommendations in the report.
3. Models are tried in order, `gemini-2.5-flash`, then `gemini-2.5-pro`, then older Flash models, so one model being unavailable does not break the feature.
4. If that fails, the app falls back to a server-side path in two steps: the proxy first extracts the text from the report image, then writes the summary from that text. (The proxy endpoints keep the older name `/api/huggingface/*`, but they call Gemini.)

The first path calls Gemini from the browser with `VITE_GEMINI_API_KEY`, so that key is part of the built site. For a real deployment, send every call through the proxy, which keeps its key (`GEMINI_API_KEY`) on the server.

The summary helps a doctor read a report faster. It is not a diagnosis.

<p align="center">
  <img alt="A doctor writing a prescription: the patient, two medicine rows with dosage, frequency and duration, a prescribed ESR test, and additional notes." src="docs/media/prescription.webp" width="880">
</p>

## Architecture

| Part | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite 7, Tailwind CSS 4, TanStack Router, Framer Motion |
| Sign-in | Firebase Authentication with email verification |
| Data | Cloud Firestore, protected by [`firestore.rules`](firestore.rules) |
| Files | Supabase Storage for uploaded medical records |
| AI | Google Gemini through `@google/generative-ai`, with a server-side fallback |
| PDFs | `@react-pdf/renderer` for invoices and the analytics report |
| Hosting | Vercel, with the AI proxy as a serverless function in [`frontend/api`](frontend/api) |

## Run it locally

You need Node.js 20 or newer, a Firebase project (Authentication and Firestore enabled) and a Gemini API key.

```sh
git clone https://github.com/SamisDone/AI-Powered-Hospital-Management-System.git
cd AI-Powered-Hospital-Management-System/frontend
npm install
cd server && npm install && cd ..
```

Create `frontend/.env` with your own values:

```sh
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
VITE_GEMINI_API_KEY=...   # used by the browser
GEMINI_API_KEY=...        # used by the proxy in frontend/server
```

Then run the AI proxy and the app in two terminals:

```sh
# terminal 1: AI proxy on http://localhost:3001
cd frontend/server && npm start

# terminal 2: the app
cd frontend && npm run dev
```

Deploy the Firestore rules with `firebase deploy --only firestore:rules`.

To make the first admin, register a normal account, then change `role` to `admin` in its `users` document in the Firebase console. The app itself cannot create an admin.

## Project structure

```
frontend/
├── src/
│   ├── pages/        patient/, doctor/, admin/, appointments/, auth/ and shared pages
│   ├── components/   layout, billing and admin PDFs, route protection
│   ├── contexts/     auth (with the user's role) and theme
│   └── lib/          Firebase and Supabase clients, the AI handlers, PDF helpers, test catalogue
├── server/           the Express AI proxy for local development
└── api/              the same proxy as a Vercel function
firestore.rules       who can read and write what
```

More detail is in [CODEBASE_GUIDE.md](CODEBASE_GUIDE.md) and [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md).

## License

[MIT](LICENSE)
