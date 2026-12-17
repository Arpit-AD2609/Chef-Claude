# Chef Claude 🧑‍🍳

Chef Claude is a React-based AI recipe assistant that suggests recipes based on ingredients you already have. Add ingredients to your list, request a recipe, and receive an AI-generated suggestion with ingredients and cooking instructions.

Built as part of the [Scrimba Fullstack Developer Path](https://scrimba.com/fullstack-path-c0fullstack) to practice React fundamentals and AI API integration.

## Features

- Add ingredients to a dynamically updated list.
- Start with a sample list of ingredients for quick experimentation.
- Generate a recipe when the list contains at least four ingredients.
- Request recipe suggestions from Claude using the Anthropic API.
- Display AI-generated Markdown as formatted recipe content.
- Includes an alternative Hugging Face/Mixtral integration in the source code.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| React | Component-based user interface and state management |
| JavaScript (JSX) | Application logic and component rendering |
| CSS | Layout and styling |
| Vite | Development server and build tool |
| Anthropic SDK | Claude recipe generation |
| Hugging Face Inference SDK | Alternative AI recipe generator |
| React Markdown | Rendering generated recipes |

## How It Works

1. Enter an ingredient and click **Add ingredient**.
2. React updates the ingredient list using state.
3. When at least four ingredients are available, click **Get a recipe**.
4. The application passes the ingredient list to the Claude API through an asynchronous function.
5. The AI returns a recipe in Markdown format, which is displayed below the ingredient list.

The current prompt allows the AI to suggest a few additional ingredients when necessary. The interface uses Claude by default; the Hugging Face function is included as an alternative but is not connected to a provider selector.

## Getting Started

### Prerequisites

- Node.js and npm compatible with the Vite version being installed.
- An Anthropic API key for Claude recipe generation.

### Installation

Open a terminal in the project directory:

```bash
npm install
npm run dev
```

Open the local URL displayed in your terminal.

### API configuration

The original Scrimba project expects the following environment variables:

| Variable | Purpose |
| --- | --- |
| `ANTHROPIC_API_KEY` | API key for Claude |
| `HF_ACCESS_TOKEN` | Hugging Face token for the alternative generator |

In Scrimba, configure these through its environment variable settings.

**Important for local development and deployment:** The exported code reads `process.env` in browser-side JavaScript. A standard local Vite setup does not expose these variables automatically, so running the development server alone may not make recipe generation functional. The current source also enables direct browser access to the Anthropic SDK. Before using real credentials or deploying the app, move AI API calls to a backend or serverless API endpoint, store the keys there as server-side environment variables, and update the React frontend to call that endpoint. Never commit API keys or expose them through client-side environment variables. The configured model identifiers may also need updating if they are no longer available.

### Available Commands

| Command | Description |
| --- | --- |
| `npm start` | Starts the Vite development server |
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Creates a production build |
| `npm run preview` | Previews the production build locally |

## Project Structure

```text
.
├── components/
│   ├── ClaudeRecipe.jsx       # Displays the generated recipe
│   └── IngredientsList.jsx   # Renders ingredients and recipe button
├── images/
│   └── chef-claude-icon.png   # Application logo
├── App.jsx                    # Main application layout
├── Header.jsx                 # Header and logo
├── Main.jsx                   # Ingredient state and recipe requests
├── ai.js                      # AI API integration and system prompt
├── index.jsx                  # React entry point
├── index.html                 # HTML entry point
├── index.css                  # Application styles
├── recipeCode.md              # Sample recipe markup
├── package.json               # Dependencies and scripts
└── vite.config.js             # Vite configuration
```

## Concepts Practiced

- React functional components and props
- State management using `useState`
- Form handling using React form actions
- Updating arrays without mutating state
- Conditional rendering and dynamic lists using `map()`
- Asynchronous programming with `async/await`
- Integrating AI APIs and writing system prompts
- Rendering Markdown content

## Future Improvements

- Move AI requests to a secure backend.
- Add ingredient removal, input validation, and duplicate prevention.
- Add loading states and user-facing error messages.
- Add a choice of AI providers.
- Improve mobile responsiveness and add automated tests.

## Credits

This is an educational project from the [Scrimba Fullstack Developer Path](https://scrimba.com/fullstack-path-c0fullstack).
