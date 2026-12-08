# Orbit Quiz

Orbit Quiz is a standalone, browser-based space trivia quiz. Answer questions about the universe, review the explanations, and track your score. The application is implemented in a single `index.html` file with no external dependencies or build step.

## Run locally

Open `index.html` directly in a modern web browser. Alternatively, start a local web server from the repository root:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy with GitHub Pages

The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the repository's static site whenever a commit is pushed to `main`. It can also be started manually from the Actions tab.

Before the first deployment, a repository administrator or maintainer must enable Pages and select **GitHub Actions** as the build and deployment source in **Settings → Pages**. The workflow uses the repository-provided `GITHUB_TOKEN` with `pages: write` and `id-token: write` permissions; no separate deployment secret is required. Ensure GitHub Actions are permitted for the repository. The workflow does not build the site because `index.html` is served directly.
