# ⚽ World Cup 2026 Family Sweepstake

A single-file web app for running a World Cup sweepstake draw with friends and family. No server, no install — just open `index.html` in a browser.

## Features

- **48 teams across 8 tiers** — all officially qualified 2026 FIFA World Cup nations
- **Tiered fairness** — teams are distributed so everyone gets an equal shot regardless of player count (2–16 players)
- **Worst → Best draw order** — weakest teams drawn first to build excitement, with batched reveals to speed through the early tiers
- **Player photos** — upload a photo for each participant
- **Live draw UI** — animated ball reveal, live assignments grid, and a sidebar tracking every team as it's drawn
- **Tournament Tracker** — after the draw, download a standalone `WC2026_Tracker.html` file that persists tournament progress via `localStorage` through the entire competition

## How to use

1. Open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge)
2. Enter player names and an entry amount (the pot is calculated automatically)
3. Optionally add a photo for each player
4. Click **Start the Draw** and tap the ball to reveal teams
5. Once all 48 teams are drawn, download the **Tournament Tracker** to follow the competition

## Draw mechanics

Teams are split into 8 tiers by tournament strength:

| Tier | Label | Teams |
|------|-------|-------|
| 1 | Favourites | France, Brazil, England, Spain, Argentina, Germany |
| 2 | Contenders | Portugal, Netherlands, Belgium, Colombia, Uruguay, USA |
| 3 | Dark Horses | Mexico, Morocco, Japan, Croatia, Senegal, South Korea |
| 4 | Capable | Switzerland, Turkey, Ecuador, Canada, Australia, Austria |
| 5 | Solid | Norway, Sweden, Czechia, Egypt, Algeria, Ghana |
| 6 | Competitive | Scotland, South Africa, Bosnia, Ivory Coast, Tunisia, Paraguay |
| 7 | Qualifiers | Iran, Saudi Arabia, New Zealand, Cape Verde, DR Congo, Uzbekistan |
| 8 | Underdogs | Qatar, Haiti, Curacao, Iraq, Jordan, Panama |

**Fairness rule:** Players with more teams (when 48 doesn't divide evenly) receive extra teams from weaker tiers, never stronger ones.

**Batch draws:** Tiers 8 & 7 draw 3 teams per click, tier 6 draws 2 at a time — so the draw reaches the exciting tiers faster.

## Tournament Tracker

The downloaded `WC2026_Tracker.html` is fully self-contained with your draw data baked in. It supports:

- Group stage elimination tracking (click teams to mark them out)
- Knockout bracket from Round of 32 through to the Final
- Live leaderboard showing each player's remaining teams
- Auto-saves progress to `localStorage` so it survives browser refreshes

## Files

```
index.html          — The draw app (all HTML/CSS/JS in one file)
images/             — Player photos uploaded during setup (auto-managed)
WC2026_Tracker.html — Generated after the draw (not in repo — created at runtime)
```

## No dependencies

Everything runs in the browser. No frameworks, no build tools, no internet connection required after the page loads.
