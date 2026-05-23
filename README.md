# Puzzle Bot

A beginner-focused chess bot that teaches you to recognize critical moments through three-tier Maia disagreement detection.

This repo was split out of [stonefish](https://github.com/chad-murphy-data/stonefish), which has returned to its original "divergence-only" Nettlesome design. The puzzle bot direction lives here.

## The Idea

Use Maia (a human-like neural chess engine) at three rating tiers to find positions where players of different strengths would diverge. Those are the moments worth slowing down for — the difference between a 1200 move and a 1500 move is exactly the kind of "puzzle" a learning player needs to see.

The bot uses these detections to:
- Play moves calibrated to the opponent's elo (presets from 500 to 2000)
- Flag puzzle positions during play
- Chat about why a move was critical

## Setup

```bash
# Install Stockfish
# Mac: brew install stockfish
# Ubuntu: sudo apt install stockfish

# Install Python deps
pip install -r requirements.txt

# Update STOCKFISH_PATH in engine.py for your system
```

For the Lichess bot you also need `berserk`. For the analysis web UI you also need `flask` and `requests`.

## Layout

- `stonefish/` — core package (config, bot, scoring, Maia integration, presets, chat, logger)
- `engine.py` — Stockfish helpers (`STOCKFISH_PATH`, `get_top_moves`, `PureStockfishBot`)
- `play_stonefish.py` — local play entry point
- `lichess_bot.py` — Lichess bot runner
- `challenge_and_watch.py` — challenge a Lichess account and tail the game
- `calibrate_maia.py` — calibrate the Maia disagreement thresholds
- `analyze_disagreements.py` — batch analysis of Maia-tier divergence
- `watch_analysis.py`, `watch_test.py` — flask-based live analysis viewers
- `test_stonefish.py` — main test suite (CI target)
- `test_puzzle_detection.py` — puzzle-detection focused tests

## Run Tests

```bash
python test_stonefish.py 2
```

## CI

`.github/workflows/test.yml` runs `test_stonefish.py` with 2 self-play games on every push.
`.github/workflows/disagreements.yml` runs Maia disagreement analysis on demand.
