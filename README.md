# 🌱 AGRI-ASSIST

**AI-assisted agricultural guidance for smarter farming decisions.**

AGRI-ASSIST is a farmer-focused web application that brings crop recommendations, fertilizer guidance, plant disease detection, soil insights, and weather information into one place. that brings crop recommendations, fertilizer guidance, plant disease detection, soil insights, and weather information into one farmer-focused web application.

---

## 🚀 Features

- **Crop Recommendations** — Get crop suggestions based on the information supplied to the application.
- **Plant Disease Detection** — Submit plant images for AI-assisted disease analysis.
- **Fertilizer Guidance** — Explore fertilizer recommendations through an AI-powered workflow.
- **Soil Guidance** — Access soil-related information to support agricultural planning.
- **Weather Insights** — View weather-oriented guidance and alerts.
- **Modern Web Interface** — Responsive forms, reusable components, and clear result views.

> **Important:** AI-generated agricultural guidance is informational. Confirm crop, disease, fertilizer, and treatment decisions with local agricultural experts and region-specific recommendations before acting.

---

## 🧰 Tech Stack

- **Framework:** Next.js 16 (App Router)
- **UI:** React 18
- **Language:** TypeScript
- **AI Workflows:** Genkit 1.x
- **AI Integration:** Google AI through Genkit
- **Backend Services:** Firebase dependencies
- **Styling:** Tailwind CSS 3
- **UI Components:** Radix UI
- **Validation & Forms:** Zod and React Hook Form
- **Charts:** Recharts

---

## 📁 Project Structure

```
AGRI-ASSIST/
├── docs/                    # Project documentation
├── src/
│   ├── app/                 # Next.js routes, layouts, and pages
│   ├── ai/
│   │   ├── flows/           # Crop, fertilizer, disease, soil, weather AI flows
│   │   └── genkit.ts        # Genkit configuration
│   └── components/
│       ├── app/             # Application forms and result components
│       └── ui/              # Reusable UI components
├── package.json
└── ...
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Node.js compatible with the installed Next.js version
- npm
- Google AI credentials for the Genkit integration

### 1. Clone the repository

```bash
git clone https://github.com/Rayyankhaan/AGRI-ASSIST.git
cd AGRI-ASSIST
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment

Create a local `.env.local` file and add the credentials required by the Google AI / Genkit integration (including `GEMINI_API_KEY` if used by your configured provider). Never commit `.env`, `.env.local`, or any populated environment file. The repository `.gitignore` excludes `.env*` files; keep the example template free of real credentials.

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:9002](http://localhost:9002).

---

## 🛠️ Available Commands

| Command | Description |
|---|---|
| `npm run dev` | Start Next.js development server on port 9002 |
| `npm run genkit:dev` | Start the Genkit development flow environment |
| `npm run genkit:watch` | Start Genkit with file watching |
| `npm run build` | Create a production build |
| `npm run start` | Run the production server |
| `npm run typecheck` | Run TypeScript checks |

---

## 🧠 AI Workflows

The AI workflow layer is organized under `src/ai/flows`. It contains the agriculture-focused flows for crop recommendations, fertilizer guidance, plant disease analysis, soil guidance, and weather-related insights.

The Genkit configuration is maintained in `src/ai/genkit.ts`.

---

## 🌐 Deployment

AGRI-ASSIST is a Next.js application and can be deployed to a platform that supports Next.js, such as Vercel.

1. Push the project to your GitHub account.
2. Import the repository into your deployment platform.
3. Configure the required Google AI and application environment variables in the platform dashboard.
4. Build and deploy the application.
5. Test each AI workflow in the deployed environment.

Deployment requires valid credentials and correctly configured external services.

---

## 🔐 Security & Responsible Use

- Never commit API keys, service credentials, or populated environment files.
- Keep private credentials on the server side.
- Treat uploaded images and user-provided information as untrusted input.
- Validate AI-generated results before presenting them as actionable guidance.
- Do not use this application as a replacement for local agronomy expertise.

---

## 🤝 Contributing

Issues, suggestions, and pull requests are welcome. For significant changes, describe the proposed update and its expected impact before submitting a pull request.

---

Built with 🌱 to make AI-assisted agricultural information more accessible.
