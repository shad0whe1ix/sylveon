# Sylveon

A React app built with [Vite](https://vite.dev/).

## Scripts

| Command           | What it does                                                        |
| ----------------- | ------------------------------------------------------------------- |
| `npm run dev`     | Start the dev server at http://localhost:5173/sylveon/ with hot reload |
| `npm run build`   | Build for production into `dist/`                                   |
| `npm run preview` | Serve the production build locally to check it                      |
| `npm test`        | Run the tests with Vitest (watch mode; `npm test -- --run` runs once) |
| `npm run lint`    | Lint with ESLint                                                    |
| `npm run deploy`  | Build and publish `dist/` to GitHub Pages                           |

The site is served under `/sylveon/` on GitHub Pages; that path is set by `base` in `vite.config.js`.
