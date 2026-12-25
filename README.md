# Free Family Feud

## About

A browser-based Christmas Family Feud game featuring a 6-team, 11-match double-elimination tournament.

- Each team matchup is head-to-head and uses a set of 3 questions.
- Teams must lose twice before they are eliminated.
- The tournament includes 33 survey questions: Questions 1-30 cover Matches 1-10, and Questions 31-33 cover Match 11.
- Match 11 is the Grand Finals, including a reset-style format when required.
- Team names and banner colors can be customized in Setup.
- Survey questions and answer keys can be added, edited, or removed in Setup.
- Game data can be exported as JSON or restored from an imported backup.
- Includes a live scoreboard, round bank, multiplier, strikes, 60-second shot clock, reveal controls, tournament bracket, TV audience window, and synchronized shame clip. The TV window shows a waiting message until the host opens the Live Board tab, then mirrors the board.
- Only the two teams in the loaded match can receive points from the live board.
- Each match tracks team points earned since that match was loaded.
- **Finish Match** compares match points, records the winner, and resets the round controls.
- Teams receive loss counts in the bracket and are marked eliminated after two losses.
- Match winners are selected only by **Finish Match**; the bracket no longer has manual winner buttons.
- The starting page supports 2, 4, or 6 teams.
- 2-team games use 9 shuffled questions and up to 3 matches; 4-team games use 21 questions and up to 7 matches; 6-team games use 33 questions and up to 11 matches.
- Grand Finals reset matches are available only when the undefeated finalist loses the championship match.
- Question packs are listed through `data/question-packs.json`; new packs can be added as JSON files in `data/`.

## Run locally

Open `index.html` directly in a browser, or start a local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

```text
FreeFamilyFeud/
├── index.html
├── assets/
│   └── audio/
│       └── YoureAnIdiot.mp3
├── data/
│   └── christmas-questions.json
├── .gitignore
└── README.md
```

## Question files

The named `Christmas Questions` pack is available at [data/christmas-questions.json](data/christmas-questions.json).
In the app's **Setup** view, use **Download Questions as CSV** to export the questions
currently in local storage as a spreadsheet-friendly file. It includes each question,
answer rank, answer text, and point value.
