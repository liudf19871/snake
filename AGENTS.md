# Repository Guidelines

## Project Structure

```
D:\code\codexdemo
+-- snake.html          # Standalone game -- HTML, CSS, and JS all in one file
+-- AGENTS.md           # This guide
+-- .agents/            # Per-agent configuration and state
+-- .git/               # Git repository metadata
```

Everything lives in a single HTML file. There are no external dependencies, build steps, or asset directories. The game runs by opening `snake.html` in any modern browser.

## Development Commands

This project has no build system, package manager, or test runner. The development workflow is straightforward:

| Action | Command |
|---|---|
| Run the game locally | Open `snake.html` in a browser |
| Preview changes | Refresh the browser after editing the file |

No server or compilation step is needed.

## Coding Style

- **Indentation**: 2 spaces. No tabs.
- **Language**: Vanilla JavaScript (ES2020+). No frameworks, transpilers, or bundlers.
- **Naming**: `camelCase` for variables and functions; `UPPER_SNAKE_CASE` for constants.
- **Formatting**: No automated formatter is configured. Manually keep lines under 100 characters where reasonable.
- **CSS**: Properties ordered by layout, appearance, typography, misc. Use `rem`/`px` units; avoid `em` for sizing.
- **Script structure**: Wrap game logic in an IIFE to avoid polluting the global scope.

## Testing Guidelines

There are no automated tests. Testing is manual:

- Open `snake.html` in a browser after each change.
- Verify basic gameplay: snake moves, eats food, grows, collides with walls and itself.
- Check the game-over overlay appears and restart works.
- Confirm high score persists across page reloads (stored in `localStorage`).

If tests are added later, place them in a top-level `tests/` directory and name test files after the module they test (for example, `snake.test.js`).

## Commit & Pull Request Guidelines

**Commit messages** follow the conventional style:

```
type: short summary

Optional body explaining motivation and context.
```

Use one of these types: `feat`, `fix`, `refactor`, `style`, `docs`, `chore`.

Examples:

```
feat: add touch swipe support for mobile
fix: prevent snake from reversing into itself
```

**Pull requests** should include:

- A concise description of what the change does and why.
- Screenshot or screen recording if the change affects the visual output.
- Mention of any manual testing performed.

## Security & Configuration

- No API keys, environment variables, or secrets are used. The game is entirely client-side.
- User data is limited to a single `localStorage` key (`snake_best`) storing the high score.
- Keep it that way: do not introduce network requests, analytics, or external scripts.
