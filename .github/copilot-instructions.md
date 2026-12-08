# Copilot instructions

## Project shape

- The app is a standalone `index.html` with inline CSS and JavaScript. Keep it dependency-free and usable by opening the file directly unless the user asks to change that.
- The question bank is the `questions` array. Each entry has a question, four answer strings, a zero-based `correct` index, and an explanation.
- `renderQuestion()` builds the quiz view; `selectAnswer()` handles scoring and feedback; `renderResults()` shows the final score and replay action. Quiz state is held in `current`, `score`, and `answered`.

## Commands and checks

- There are no build, test, or lint commands configured in the project.
- For a manual check, play through the quiz and verify correct and incorrect answers, score/progress updates, the results screen, and replay.

## Project conventions

- Keep presentation and interaction in `index.html`; there is no framework or module structure.
- Use the CSS custom properties in `:root` for shared colors and update the `prefers-color-scheme: dark` values alongside light-theme changes.
- Preserve native button controls, visible keyboard focus, the answer group label, live feedback, and progress-bar ARIA values when changing the quiz interface.
- Keep decorative content hidden from assistive technology, and respect `prefers-reduced-motion` for animations and transitions.
- Keep quiz progression predictable: lock answers after selection, allow continuing only after answering, and reset `current` and `score` when replay starts.
- Keep at least seven concise, useful comments in the code; explain non-obvious relationships or decisions rather than restating the code.
