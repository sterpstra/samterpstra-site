# samterpstra.com

Personal games and data hub hosted on Cloudflare Pages.

## Structure
- `index.html` — Main homepage (`www.samterpstra.com`)
- `games/index.html` — Games arcade menu (`www.samterpstra.com/games/`)
- `games/cosmic-catch/index.html` — Cosmic Catch HTML5 game
- `data/index.html` — Searchable data hub (`www.samterpstra.com/data/`)

## Adding a New Game
1. Create a new folder inside `games/` (for example: `games/my-new-game/`) and place its `index.html` inside.
2. Add a card linking to `./my-new-game/index.html` inside `games/index.html` (and optionally on the root `index.html`).
3. Upload/commit to GitHub — Cloudflare Pages publishes automatically in ~30 seconds.
