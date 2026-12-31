# @VnamebotV1 — Lichess chess bot (~2600 Elo)

A chess bot for the [Lichess Bot API](https://lichess.org/api), playing from the
[**@VnamebotV1**](https://lichess.org/@/VnamebotV1) account at a calibrated
strong-Grandmaster level (~2600 Elo). The project's second account is
[**TimaTurchaninov**](https://lichess.org/@/TimaTurchaninov)
(Classical ~1368, 1805 games since March 2026).

## How it plays at ~2600 Elo

Raw [Stockfish](https://stockfishchess.org/) runs at 3400–3500+ Elo — too strong
and not human-like. Four mechanisms bring the bot down to a believable ~2600:

- **Grandmaster opening book** (`data/openings.json`) — 27 weighted lines of a
  ~2600 repertoire: [Ruy Lopez](https://lichess.org/learn#/5), Italian, Scotch,
  Petroff, Sicilian (Najdorf, Classical, Rossolimo, Taimanov/Kan, Alapin), French,
  Caro-Kann, Scandinavian, Queen's Gambit, Slav, Nimzo-Indian, Catalan, King's
  Indian, London, English, Réti.
- **Calibrated move choice** — WDL Softmax over the top-5 Stockfish candidates
  (depth 12–15, temperature ≈ 0.015, ~4 cp noise) with a hard 55 cp blunder cap.
  Expected ACPL ~10–18 cp — what ~2600 Elo looks like in
  [Lichess blitz and rapid](https://lichess.org/player).
- **Exact endgames** — the official
  [Lichess Syzygy Tablebase API](https://tablebase.lichess.ovh/standard) for
  positions with six pieces or fewer, so basic mates (K+Q, K+R vs K) always convert.
- **Mate guard and time management** — forced mates convert in the fewest moves;
  clock time is allocated dynamically across Bullet, Blitz, Rapid, Classical and
  Correspondence, with an emergency mode to avoid flagging.

## What it does

- Handles the full [Lichess Bot API](https://lichess.org/api): auto-reconnect to
  the event and game streams with exponential backoff, plays several games
  concurrently through an engine pool.
- Filters incoming challenges: rated/casual, all time formats, Standard and
  Chess960, UltraBullet refused, a cap on simultaneous games.
- Draw logic: accepts in equal endgames, declines when better, offers in
  dead-equal positions after move 40; claims victory when the opponent
  disconnects.
- Chat commands (`!elo`, `!eval`, `!help`), Chess960 and non-standard starting
  positions, and a startup token check that warns if the token belongs to a
  different account.

## Getting it running

1. Create a [Lichess API token](https://lichess.org/account/oauth/token) with
   `bot:play` for the `@VnamebotV1` account and put it in `.env` as
   `LICHESS_TOKEN`.
2. Install Stockfish — the included `setup_stockfish.py` script fetches the right
   official release for Windows, Linux or macOS (system package managers work too).
3. Upgrade the account to BOT status once — only possible for an account with zero
   games played, and the change is irreversible.
4. Run the included check (token, BOT status, engine), then start the bot; the
   `docker-compose.yml` runs it 24/7 with the config and opening book mounted
   read-only.

## Configuration

A single `config.json` controls playing strength and behaviour: the strength mode
(`calibrated` for the GM-Softmax setup, or `uci_elo` for Stockfish's built-in
`UCI_Elo`), target rating (tunable roughly 2580–2630), softmax temperature, the
blunder cap, the depth ceiling, whether the opening book is used, and the maximum
number of concurrent games. The shipped `config.json` holds the live values; the
`README.md` documents the ~2600 calibration the bot is known to play at.

Links: [bot profile on Lichess](https://lichess.org/@/VnamebotV1) ·
[second account, TimaTurchaninov](https://lichess.org/@/TimaTurchaninov) ·
[Lichess Bot API docs](https://lichess.org/api) ·
[Syzygy tablebase service](https://tablebase.lichess.ovh/standard).
