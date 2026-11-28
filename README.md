# CookMate AI

**CookMate AI** is an AI-powered home cooking instructor that helps users prepare meals through natural, hands-free voice interaction. It uses OpenAI's Realtime API to understand spoken questions, guide users through recipes, and respond immediately while they cook.

> CookMate AI is currently being developed as a new project.

## Project Overview

Cooking a new recipe often requires stopping to read instructions, search for substitutions, track timing, or clarify a technique. CookMate AI turns a recipe into an interactive conversation: users can ask what to do next, request ingredient alternatives, check quantities, or get an explanation of a cooking term without repeatedly navigating a screen.

The project is designed around a simple, accessible kitchen workflow:

1. Choose or enter a supported recipe.
2. Begin a voice session.
3. Listen to clear, step-by-step guidance.
4. Ask questions whenever clarification is needed.
5. Continue through the recipe at a natural pace.

## Problem Statement

Home cooks commonly face:

- Distracting and difficult-to-read screens while preparing food
- Long, text-heavy recipes that are hard to follow step by step
- Confusion about unfamiliar terms and techniques
- Ingredient substitutions for allergies, preferences, or missing items
- Difficulty estimating portions and cooking times
- Constantly switching between cooking, timers, and recipe instructions

## Solution

CookMate AI provides an active, conversational cooking companion that combines structured recipe guidance with real-time AI voice interaction.

Instead of merely reading a recipe aloud, the assistant can:

- Explain the current step in plain language
- Repeat or simplify instructions
- Answer follow-up cooking questions
- Suggest practical ingredient substitutions
- Help with quantities and timing
- Keep the cook focused on the next actionable task

## Key Features

- **Real-time voice conversation** powered by the OpenAI Realtime API
- **Step-by-step recipe guidance** that moves from preparation through serving
- **Context-aware follow-up questions** based on the selected recipe and current step
- **Hands-free assistance** for asking questions while cooking
- **Ingredient substitution guidance** subject to the user's dietary and allergy needs
- **Clear cooking explanations** for techniques, measurements, and terms
- **Responsive interface** suitable for use in a kitchen environment
- **Safety-first prompts** that encourage users to verify allergies, temperatures, and cooking doneness

## Technology Stack

The exact implementation may evolve, but the intended stack is:

| Area | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript (or a modern framework) |
| Voice AI | OpenAI Realtime API |
| Real-time communication | WebRTC or WebSocket-based audio streaming |
| Recipe data | Structured local recipe data or a future recipe service |
| Backend | Serverless functions or a lightweight API server |
| Environment configuration | Environment variables |
| Deployment | Platform-compatible static hosting and serverless/backend deployment |

Because this repository is still empty, framework-specific dependencies have not yet been committed. Installation commands below should be updated when application files are added.

## AI Voice Architecture

The voice experience is designed around a low-latency, bidirectional audio flow:

```text
User microphone
      ↓
Browser audio capture
      ↓
Secure realtime connection
      ↓
OpenAI Realtime API
      ├── Speech transcription
      ├── Recipe and context understanding
      ├── Safety and instruction guidance
      └── Natural voice response generation
      ↓
Streaming audio returned to browser
      ↓
Speaker output
```

### Architecture goals

- Stream audio in real time rather than relying on separate record-and-upload cycles.
- Keep the selected recipe and current step available as conversational context.
- Use short, actionable spoken responses that are easy to follow in a kitchen.
- Keep API credentials on the server or in secure ephemeral session credentials rather than exposing them in browser code.
- Let the user interrupt or redirect the assistant as needed.

### Prompt and context design

The assistant should receive:

- The selected recipe title and version
- Ingredients and quantities
- Ordered preparation and cooking steps
- The user's current step
- Dietary preferences and declared allergies
- A system instruction emphasizing safe, accurate, concise guidance

The assistant should not claim that food is safe when doneness, storage, or allergen details have not been verified.

## How the Cooking Assistant Works

1. **Recipe selection**: The user chooses a recipe or adds recipe information to the session.
2. **Context setup**: Recipe details, preferences, and starting step are supplied to the voice session.
3. **Voice connection**: The browser establishes a secure realtime audio connection.
4. **Guided start**: The assistant introduces the recipe and explains the first step.
5. **Interactive cooking**: The user asks questions, requests repetition, or moves to the next step.
6. **Step tracking**: The interface updates the active step as the conversation progresses.
7. **Completion**: The assistant summarizes the finished dish and optional serving guidance.

## Supported Recipes

The initial scope should include a small set of reliable, structured recipes. Recipe support may initially include:

- Scrambled eggs
- Classic grilled cheese sandwich
- Tomato pasta
- Vegetable fried rice
- Chicken stir-fry
- Pancakes
- Simple homemade soup
- Basic salad with dressing

The exact recipe catalogue will be defined when recipe data is added to the project. Nutrition, dietary suitability, and allergen information should be clearly verified before being presented as guaranteed.

## Installation

### Prerequisites

- Git
- Node.js 18 or later
- npm or pnpm
- An OpenAI API account with access to the required Realtime API model
- A modern browser with microphone support

### Clone the repository

```bash
git clone https://github.com/adelinetanxh/cookmate-ai.git
cd cookmate-ai
```

## Required Environment Variables

Create a local environment file based on the application configuration. Never commit real credentials.

```dotenv
# OpenAI API credentials (server-side only)
OPENAI_API_KEY=your_openai_api_key

# Optional: explicitly select the Realtime API model
OPENAI_REALTIME_MODEL=your_realtime_model_name

# Optional: application configuration
PORT=3000
NODE_ENV=development
```

Use placeholder values only. If the implementation uses an ephemeral-token backend, store the long-lived API key only on the backend and return short-lived session credentials to the browser.

Before opening the application, verify which environment-variable names are used by the implementation. Do not expose `OPENAI_API_KEY` with a public `NEXT_PUBLIC_`, `VITE_`, or similarly browser-exposed prefix.

## Local Setup

The repository does not yet contain package manifests or source code. A typical setup after the application is added may look like this:

```bash
npm install
npm run dev
```

Then open the local URL printed by the development server and allow microphone access when prompted.

When a backend server is added, run it according to its package scripts. Example:

```bash
npm run dev:server
npm run dev:client
```

For production-style testing, use HTTPS or a secure localhost URL because browsers restrict microphone access on insecure origins.

## Project Structure

A planned structure is shown below. Actual paths may differ once implementation begins:

```text
cookmate-ai/
├── src/                 # Application source code
├── public/              # Static assets
├── data/                # Structured recipes
├── server/              # Secure API and realtime session setup
├── tests/               # Unit and integration tests
├── .env.example         # Safe environment-variable template
└── README.md
```

## Security and Privacy

- Never commit API keys, secrets, or credentials.
- Keep server credentials outside client-side code.
- Prefer short-lived ephemeral credentials for browser realtime sessions.
- Obtain clear microphone permission before starting audio capture.
- Add a visible control to mute or end the voice session.
- Minimize retention of voice transcripts and user health or allergy information.

## Future Improvements

- Add a curated, versioned recipe database
- Provide text fallback and captions for the voice interaction
- Support multiple languages and accents
- Add household and serving-size scaling
- Add timer and visual progress integration
- Allow users to save favorites and cooking history
- Provide dietary filters and allergen warnings
- Support camera-based ingredient identification
- Add offline recipe viewing
- Improve speech interruption and barge-in handling
- Add user-controlled memory for preferences and utensils
- Introduce automated tests for recipes and safety-critical prompts
- Publish a mobile-friendly and voice-first interface

## Contributing

Contributions are welcome once the application structure and contribution workflow are established.

Before submitting a change:

1. Create a focused branch.
2. Keep API credentials out of source control.
3. Add tests for behavior that affects recipe correctness or voice interactions.
4. Update documentation when setup or environment variables change.
5. Open a pull request with a clear description and testing notes.

## License

License information has not yet been added. Update this section once a license is selected.

## Repository

- GitHub: https://github.com/adelinetanxh/cookmate-ai
