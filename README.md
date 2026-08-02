# Kuga Man

Kuga Man is an original, asset-free maze-chasing game made with vanilla HTML, CSS, and JavaScript. Collect all data dots, grab power cores, and outsmart four Glitch Guards.

## Features

- Responsive Canvas game with keyboard, swipe, and touch-button controls
- Four enemies with different targeting personalities
- Power mode, score multipliers, lives, high-score persistence, pause, and sound
- No dependencies, build tools, trackers, or external assets
- Ready to deploy on GitHub Pages

## Run locally

Because the game is fully static, open `index.html` directly or serve the folder:

```bash
python3 -m http.server 8080
```

Then visit <http://localhost:8080>.

## Controls

| Action | Control |
| --- | --- |
| Move | Arrow keys, WASD, swipe, or on-screen arrows |
| Start / resume | Enter or Space |
| Pause | P or Escape |
| Sound | Sound button |

## Publish with GitHub Pages

1. Create an empty GitHub repository and add it as this project's remote.
2. Commit the files and push the `main` branch.
3. In the repository's **Settings → Pages**, set **Source** to **GitHub Actions**.
4. The included `.github/workflows/pages.yml` workflow will deploy the site.

You can also use GitHub Pages' “Deploy from a branch” option and serve the repository root.

## Originality

This project takes inspiration from the maze-chase genre. Its source, visual design, maze, names, and generated sound effects are original and do not include assets or code from Pac-Man or the reference project.

## License

MIT — see [LICENSE](LICENSE).
