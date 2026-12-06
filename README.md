# CS Entry Prep

A single-page MCQ practice website for **11th and 12th class Computer Science** entry test preparation. Practice chapter by chapter, get instant feedback on every answer, and climb a live leaderboard.

## Features

- **Chapter-wise practice** for 11th and 12th class, with the option to resume where you left off
- **Instant feedback** after every question, showing the correct answer
- **Answer review** at the end of each chapter, including explanations
- **Live leaderboard** ranked by the number of MCQs done, with accuracy shown alongside
  - Gold, silver and bronze highlights for ranks 1, 2 and 3
  - New players are ranked after existing players and start with 0 MCQs done
- **Nicknames allowed**: players can join with a nickname to stay anonymous
- **Delete my data**: a player can delete their rank and scoreboard entry at any time by typing their exact name to confirm
- **Responsive design**: a mobile layout, plus a laptop/desktop layout with a landing page, header navigation and footer

## Tech stack

- Plain HTML, CSS and JavaScript in a single file (`index.html`), no build step
- [Supabase](https://supabase.com) (Postgres) for the leaderboard, accessed through RPC functions

## Run locally

No installation is needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Supabase setup

The leaderboard expects these tables and functions in the `public` schema:

| Name | Type | Purpose |
| --- | --- | --- |
| `players` | table | Player name and a hashed device key |
| `answered` | table | One row per player and question, with whether it was correct |
| `join_player(p_name, p_pin)` | function | Creates a player or signs back in |
| `submit_answer(p_name, p_pin, p_key, p_correct)` | function | Saves an answer |
| `get_scoreboard(p_name, p_limit)` | function | Returns the ranked leaderboard |
| `delete_player(p_name, p_pin)` | function | Deletes a player and their answers |

Row-level security is enabled on both tables, and all access goes through the functions above.

In `index.html`, set your own project URL and publishable key:

```js
const SB_URL = "https://YOUR-PROJECT.supabase.co", SB_KEY = "sb_publishable_...";
```

Only use the **publishable** key in this file. Never put a `service_role` or secret key in front-end code.

## Deploy with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The site will be live at `https://YOUR_USERNAME.github.io/REPO_NAME/`.

## Project structure

```
.
├── index.html   # the whole app: markup, styles, question bank and scripts
└── README.md
```

## License

All rights reserved. Add a license file here if you want others to reuse the code.
