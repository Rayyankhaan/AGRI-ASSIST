# AGRI-ASSIST

AGRI-ASSIST is an AI-assisted agriculture guidance application built with Next.js, React, TypeScript, and Genkit. It brings several farmer-oriented recommendation and information workflows into one web interface.

## Features

- Crop recommendations with image-supported results.
- Fertilizer recommendation workflow.
- Image-based plant disease detection.
- Soil guidance.
- Weather-based alerts.
- Form-driven user interface with reusable UI components.

AI recommendations are informational and should be validated against local agricultural conditions and expert advice before being used for crop, pesticide, or fertilizer decisions.

## Technology

- Next.js App Router and React
- TypeScript
- Genkit with Google AI integration
- Firebase dependencies
- Tailwind CSS and Radix UI components
- Zod and React Hook Form

## Getting started

Requirements: Node.js and npm.

```bash
git clone https://github.com/Rayyankhaan/AGRI-ASSIST.git
cd AGRI-ASSIST
npm install
```

Configure the environment required by the Genkit Google AI integration, then run:

```bash
npm run dev
```

The development script uses port 9002. Open http://localhost:9002.

## Useful scripts

- npm run dev — start the Next.js development server
- npm run genkit:dev — start the Genkit development flow environment
- npm run genkit:watch — start Genkit with file watching
- npm run build — create a production build
- npm run start — run the production server
- npm run typecheck — run TypeScript checks

## Project structure

- src/app — Next.js routes and layouts
- src/ai/flows — crop, fertilizer, disease, soil, and weather AI flows
- src/ai/genkit.ts — Genkit configuration
- src/components/app — application forms and result components
- src/components/ui — reusable interface components
- docs — project documentation

## Configuration and safety

Do not commit API keys or populated environment files. Review generated recommendations, especially those involving plant disease, fertilizer quantities, and weather-sensitive actions. This project does not replace local agronomy expertise.
