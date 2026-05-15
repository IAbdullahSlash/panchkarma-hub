# Panchkarma Hub (Ayursutra)

Calm, patient-first Panchakarma companion built with Next.js. It guides a user from signup and goals survey to a daily dashboard where they can book sessions, track recovery, get reminders, and share feedback with an AI voice assistant.

## ✨ What this app does

- 🧭 **Onboarding**: signup/login demo + a goals survey that captures symptoms, preferred time window, and therapy preferences.
- 📅 **Scheduling**: book, reschedule, or cancel sessions; each action creates or updates session status in the local store.
- 📈 **Progress tracking**: line charts for pain, energy, and sleep plus a derived overall improvement score.
- 🔔 **Reminders & alerts**: auto-generated pre/post reminders and system notices; in-app toggles for email/SMS (simulated).
- 🗣️ **AI voice assistant**: voice capture with transcript view; can also accept typed input and speaks back responses.
- 🧾 **Feedback & media**: post-session ratings, notes, side effects, and optional image/video attachments.
- 👤 **Profile & export**: edit profile details, therapy preferences, and session goals; download session history as CSV.
- 🧪 **Prototype-friendly**: everything runs client-side with LocalStorage + SWR so it works without a backend.

## 🧩 Pages & flows

- **Home**: calm hero and quick entry to dashboard or auth.
- **Auth**: signup/login demo that stores profile details locally.
- **Survey**: captures goals, symptoms, preferred time window, therapy choice.
- **Dashboard**:
	- progress charts, milestones, and improvement score
	- session booking + session list with reschedule/cancel
	- reminders sidebar with quick “mark read”
	- AI assistant launcher
- **Scheduling**: standalone session management.
- **Feedback**: manual form + AI assistant for post-session notes.
- **Notifications**: preference toggles + reminder list.
- **Profile**: update details + CSV export.
- **Support**: FAQ + contact guidance.

## 🧠 Data model (client-side)

LocalStorage + SWR provides a lightweight patient data layer:

- Profile (name, age, preferences, notification prefs)
- Sessions (scheduled/completed/canceled)
- Notifications (pre/post/system)
- Feedback (ratings, notes, optional media)
- Progress points + milestones

Notifications are generated based on session timing (pre/post) and saved locally for demo use.

## 🤖 AI assistant

- **Route**: `/api/assistant`
- If `OPENAI_API_KEY` is missing, a helpful fallback response is returned.
- When present, it uses an OpenAI model with a compassionate, non-diagnostic system prompt.
- Voice UI uses the browser Web Speech API when available.

## 🎨 Visual language

- Soft green topbar gradient
- Frosted cards and airy background gradients
- Simple chart palette aligned to the brand

## 🗂️ Project structure (high level)

```
app/
	page.tsx                # Landing page
	auth/                   # Signup/login
	survey/                 # Goals & symptom intake
	dashboard/              # Primary patient experience
	scheduling/             # Session booking
	progress/               # Completion + rating trends
	feedback/               # Feedback + AI assistant
	notifications/          # Preferences + reminder list
	profile/                # Patient profile + CSV export
	support/                # FAQ + contact
	api/assistant/route.ts   # AI assistant endpoint
components/
	ai-voice-assistant.tsx   # Voice UI + chat transcript
	connect-google-fit.tsx  # Mock Google Fit connect
	site-header.tsx         # Top navigation
lib/
	patient-store.ts        # LocalStorage data layer
	csv.ts                  # CSV export helper
```

## 🧭 How the core flow works (visual)

```mermaid
flowchart LR
	A[Signup / Login] --> B[Survey]
	B --> C[Dashboard]
	C --> D[Book Session]
	D --> E[Notifications]
	C --> F[Feedback]
	F --> G[Progress]
	C --> H[Profile]
```

## 🧰 Tech stack

- **Next.js App Router**
- **React + TypeScript**
- **Tailwind CSS** + component primitives
- **SWR** for client-side data caching
- **Recharts** for progress visuals

---

Made with care for a calm, Ayurvedic experience 🌿🕊️