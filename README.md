# TdRWeb

TdRWeb is a web-based auditory fatigue test built with Astro. It plays a series of audio samples and asks the participant whether each recording has been modified.

The test is available in Catalan and contains 12 questions. At the end, the results page compares the participant's answers with the configured correct answers and shows the number of correct, incorrect, and unknown responses.

## Tech stack

- [Astro](https://astro.build/) - pages and static site rendering
- [React](https://react.dev/) - available for interactive UI components
- [Tailwind CSS](https://tailwindcss.com/) - utility-first styling integration
- [Supabase](https://supabase.com/) - project data configuration
- TypeScript

## Requirements

- Node.js 22.12 or newer
- pnpm

## Getting started

1. Clone the repository:

   ```sh
   git clone https://github.com/turbocat009/TdRWeb.git
   cd TdRWeb
   ```

2. Install dependencies:

   ```sh
   pnpm install
   ```

3. Create the local environment file:

   ```sh
   cp .env.example .env
   ```

4. Add your Supabase project values to `.env`:

   ```env
   PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   ```

   These variables are exposed to the browser as public configuration. Never place a Supabase service-role key or another secret in a `PUBLIC_` variable.

5. Start the development server:

   ```sh
   pnpm dev
   ```

   Open `http://localhost:4321`.

## Available commands

| Command | Action |
| :--- | :--- |
| `pnpm dev` | Start the local development server |
| `pnpm build` | Create a production build in `dist/` |
| `pnpm preview` | Preview the production build locally |
| `pnpm astro check` | Run Astro project checks |
| `pnpm astro -- --help` | Display Astro CLI help |

## Project structure

```text
public/
├── audio/       # Audio samples used by the test
├── favicon.ico
├── favicon.svg
└── svg/
src/
├── components/  # Reusable Astro UI components
├── consts/      # Test question and answer definitions
├── layouts/     # Shared page layout
├── lib/         # Supabase client configuration
├── pages/       # Introduction, test, and results pages
└── styles/      # Global styles
.env.example    # Example public environment variables
astro.config.mjs
package.json
pnpm-lock.yaml
```

## Test flow

1. `/` presents the test introduction.
2. `/test` presents the audio questions and three response options:
   - No Modificat
   - No Ho Sé
   - Modificat
3. `/results` calculates and displays the participant's score.

During the test, answers are stored in browser `sessionStorage` so results remain available until the session ends or the results are cleared.

## Contributing

1. Create a branch from `main`.
2. Make your changes and run `pnpm build`.
3. Open a pull request with a clear description of the change.
