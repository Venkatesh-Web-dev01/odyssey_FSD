# 🌍 Odyssey FSD (Full Stack Travel Planning Platform)

Odyssey FSD is an AI-powered, full-stack travel itinerary generator and trip management platform. It allows users to create customized travel plans, visualize routes with interactive maps, chat with an AI assistant for recommendations, manage trip budgets, export itineraries to PDF, and sync schedules with Google Calendar.
Actually this repository is my Full Stack Development project.
It is a travelling management platform.
it helps for travellers.
And user for the travellers.

<p align="center">
  <strong>An AI-powered, full-stack travel itinerary generator and trip management platform.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18.x-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node" />
  <img src="https://img.shields.io/badge/AI-Gemini%2FOpenAI-8E44AD?style=flat-square" alt="AI" />
  <img src="https://img.shields.io/badge/Vite-5.x-646CFF?style=flat-square&logo=vite&logoColor=black" alt="Vite" />
</p>

---

⚡Core Concept & Workflow
Trip Creation & AI Generation: Users input trip details (destination, dates, budget, preferences) via TripForm.jsx. The request hits itineraryAIService.js, which dynamically generates a personalized itinerary.

Interactive Visualization & Mapping: MapView.jsx communicates with geocodingService.js to place location markers and calculate routes for daily activities.

AI Travel Assistant: ChatPanel.jsx lets users refine their plans in real-time by chatting with the AI travel connector.

Budget & Exports: BudgetSummary.jsx calculates expenses, while pdfService.js allows users to export full itineraries offline and calendarService.js syncs trip events to calendar applications.

<dl>
  <dt><strong>🧠 AI-Driven Planning</strong></dt>
  <dd>Enter your destination, dates, budget, and travel preferences. The backend AI engine processes your input to generate optimized multi-day itineraries tailored to your style.</dd>
  <br/>
  <dt><strong>🗺️ Interactive Mapping & Routing</strong></dt>
  <dd>Daily activities and destinations are auto-geocoded and mapped visually, allowing you to inspect locations and step-by-step route navigation.</dd>
  <br/>
  <dt><strong>💬 Real-Time AI Travel Assistant</strong></dt>
  <dd>An integrated chat interface lets you tweak, refine, or request local recommendations dynamically without starting over.</dd>
  <br/>
  <dt><strong>💰 Budgeting & Export Integration</strong></dt>
  <dd>Features expense tracking, Google Calendar sync for schedule management, and print-ready PDF export options for offline travel access.</dd>
</dl>


   ## 🤖 Advanced AI Architecture & Data Flow
   
```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                   CLIENT LAYER (React + Vite)                          │
│                                                                                        │
│   [ User Action ] ──► [ TripForm.jsx / ChatPanel.jsx ]                                 │
│                                │                                                       │
│                                ▼ (REST / JSON Payload)                                 │
└────────────────────────────────┬───────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              API & BACKEND LAYER (Node.js / Express)                   │
│                                                                                        │
│   [ tripRoutes.js ] ──► [ tripController.js ] ──► [ Input Validator / Sanitizer ]     │
│                                                             │                          │
└─────────────────────────────────────────────────────────────┼──────────────────────────┘
                                                              │
                    ┌─────────────────────────────────────────┴─────────────────────────────────────────┐
                    │                                                                                   │
                    ▼                                                                                   ▼
┌───────────────────────────────────────┐                               ┌───────────────────────────────────────┐
│        AI INFERENCE ORCHESTRATION     │                               │      GEOSPATIAL & ROUTE ENGINE        │
│                                       │                               │                                       │
│  ┌─────────────────────────────────┐  │                               │  ┌─────────────────────────────────┐  │
│  │    itineraryAIService.js        │  │                               │  │      geocodingService.js        │  │
│  └────────────────┬────────────────┘  │                               │  └────────────────┬────────────────┘  │
│                   │                   │                               │                   │                   │
│   • Prompt Engineering & Context      │                               │   • Forward / Reverse Geocoding       │
│   • Schema-Enforced JSON Output       │                               │   • Multi-stop Distance & Routing     │
│   • Fallback & Retry Strategy         │                               │   • Spatial Coordinate Caching        │
│                   │                   │                               │                   │                   │
│                   ▼                   │                               │                   ▼                   │
│       ┌───────────────────────┐       │                               │       ┌───────────────────────┐       │
│       │   LLM API (AI Model)  │       │                               │       │  Maps & Geocode API   │       │
│       └───────────────────────┘       │                               │       └───────────────────────┘       │
└───────────────────┬───────────────────┘                               └───────────────────┬───────────────────┘
                    │                                                                       │
                    └─────────────────────────────────────────┬─────────────────────────────┘
                                                              │
                                                              ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                          DATA CONVERGENCE & PERSISTENCE LAYER                          │
│                                                                                        │
│                  ┌───────────────────────────────────────────────────────┐             │
│                  │  database.js (PostgreSQL / MongoDB Persistence)       │             │
│                  └──────────────────────────┬────────────────────────────┘             │
│                                             │                                          │
│                    ┌────────────────────────┴────────────────────────┐                 │
│                    │                                                 │                 │
│                    ▼                                                 ▼                 │
│     ┌─────────────────────────────┐                   ┌─────────────────────────────┐  │
│     │      pdfService.js          │                   │    calendarService.js      │  │
│     │  (Exportable Document Data) │                   │  (Google Calendar Sync API) │  │
│     └─────────────────────────────┘                   └─────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────────────────┘



Based on the files and README in the odyssey_FSD repository, it primarily uses JavaScript (along with HTML and CSS for the web interface), as indicated by:

Frontend & UI files: .jsx (App.jsx, TripForm.jsx, MapView.jsx, ChatPanel.jsx, BudgetSummary.jsx, HomePage.jsx, TripPage.jsx, Header.jsx, ItinerarySkeleton.jsx, TravelConnector.jsx, main.jsx), .css, and index.html.


Backend & service files: .js (api.js, calendarService.js, database.js, errorHandler.js, geocodeController.js, geocodingService.js, healthRoutes.js, itineraryAIService.js, migrations.js, pdfService.js, schemas.js, tripController.js, tripRoutes.js, tripService.js, vite.config.js, and index.js variants).



Key Capabilities at a Glance:

🧠 AI Itinerary Engine: Rapid multi-day itinerary generation tuned to budgets and user interests.

🗺️ Interactive Map Route Visualization: Visual route calculation and pin placement for daily activities.

💬 Conversational Travel Assistant: In-app AI chat for quick plan adjustments and local insights.

💰 Integrated Budget Tracking: Clear breakdown of estimated costs (stay, travel, food, events).

📅 Google Calendar Sync: One-click integration to sync itineraries directly with personal schedules.

📄 Offline PDF Export: Easily export clean, printable PDF documents for offline travel.


How to Install Node.js & JavaScript Runtime:

To run and develop the JavaScript codebase locally, install Node.js (which includes npm, the Node package manager):

1. Download Node.js: Get the current Long-Term Support (LTS) release from the official Node.js website, or install it via your OS package manager / version manager (nvm on macOS/Linux, nvm-windows or winget on Windows).

2. Verify the installation: Open your terminal and run:
Bash
node -v
npm -v

3. Install project dependencies: From the repository folder containing package.json, install the required packages:

Bash
npm install

 AFTER INSTALLATION YOU CAN DO:
 1.Set up environment variables:Before first run.Copy env.example (or env (5).example) to .env and fill in your AI API key, geocoding/maps key, database connection string, and Google Calendar credentials.Verification: A .env file exists in your project root with non-empty values for required keys.

2.Prepare the database:migrations.js / database.js.Ensure PostgreSQL or MongoDB is running (per database.js), then run your database setup/migration script from migrations.js if your repo has a script for it.Verification: The database connection succeeds without ECONNREFUSED or auth errors.

3.Start the backend and frontend:package.json scripts.Check package.json (and any variant package*.json files in the root—notice there are multiple index*.js and package*.json uploads) to see which start/dev scripts are wired up, then launch the server and Vite client.Verification: The API health route (healthRoutes.js) responds and the Vite dev URL loads in Chrome.

4.Test the core workflows:End-to-end check.Create a trip via TripForm.jsx to verify itineraryAIService.js, inspect pins/routes in MapView.jsx, tweak a plan in ChatPanel.jsx, check BudgetSummary.jsx, and test pdfService.js and calendarService.js.Verification: A generated itinerary persists across refreshes and exports/syncs cleanly.


Core Capabilities:
1.AI itinerary generation: Collects destination, dates, budget, and preferences via TripForm.jsx and sends them through itineraryAIService.js to build a multi-day plan.

2.Interactive mapping & routing: Uses MapView.jsx and geocodingService.js to place markers and calculate routes for daily stops.

3.Conversational adjustments: Lets users tweak plans or ask for local recommendations in real time via ChatPanel.jsx.

4.Budgeting, PDFs & calendar sync: Summarizes expenses in BudgetSummary.jsx, exports offline-ready documents via pdfService.js, and syncs events through calendarService.js.
