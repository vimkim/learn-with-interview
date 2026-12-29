<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="learn-with-interview: Claude Code plugin for Socratic drills backed by SQLite EMA mastery gates">
  </picture>
</p>

<p align="center"><strong>English</strong> · <a href="./README.ko.md">한국어</a></p>

`learn-with-interview` is a Claude Code plugin that turns any paper, article, or document into a one-question-at-a-time Socratic drill. It scores each answer across four rubric dimensions, tracks a running exponential moving average (EMA) in SQLite, and stops only after you clear the mastery gate, hit the 20-round cap, or type `stop`.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="Workflow diagram showing Claude Code SKILL.md and bin/lwi SQLite CLI splitting reading, concept extraction, targeted questioning, EMA scoring, early stop, and report generation">
  </picture>
</p>

Claude reads the source (`Read` for local files and PDFs, `WebFetch` for URLs), extracts 5 to 12 concepts, and asks one multiple-choice question per round targeting whichever dimension has the lowest EMA. After you answer, Claude quotes the source in its critique and sends the probed scores to `bin/lwi`. The Python stdlib CLI owns SQLite persistence, EMA math (`alpha = 0.4`), streak counting (`>= 0.80` for 2 consecutive rounds), and final markdown report generation.

## Quickstart

Requirements: Claude Code 2.1+ and Python 3.6+ on `PATH` (stdlib only: `sqlite3`, `argparse`, `json`, `hashlib`).

```bash
# Try it for one session without registering a marketplace
claude --plugin-dir /path/to/learn-with-interview

# Or register locally via justfile (inspect recipes with: just --choose)
just install
```

Then start a drill inside Claude Code:

```text
/learn-with-interview:start ./papers/raft-consensus.pdf
```

To install from a published marketplace instead, run `/plugin install learn-with-interview@<your-marketplace>`. See the [Claude Code plugins documentation](https://code.claude.com/docs/en/plugins) for marketplace setup.

## Usage and rubric

Input arguments are auto-detected:

```text
/learn-with-interview:start ./path/to/material.md
/learn-with-interview:start https://example.com/article
/learn-with-interview:start ./paper.pdf
```

- `http://` or `https://`: fetched with `WebFetch`.
- Any other path: loaded with `Read` (PDFs use the `pages` parameter).
- Empty argument: the skill asks once for a source.
- Early exit: type `stop`, `quit`, or `enough` during any round to end with `USER_STOPPED` and still write the final report.
- Resume: passing the same source matches the active session by SHA-256 of the source string plus the first 64 KB of local file content. Start clean with `lwi init --fresh "<source>"` or delete `.learn-with-interview.db`.

### Rubric dimensions

Every round probes the dimension with the lowest current EMA and presents one question with three options plus free-text "Other":

| Dimension | What it measures |
|---|---|
| Recall | States facts from the material correctly |
| Reasoning | Explains why the mechanism works instead of restating facts |
| Application | Applies the concept to a scenario not in the material |
| Synthesis | Connects concepts, critiques claims, or names limitations |

Score anchors: `1.0` exact, `0.7` mostly correct with a minor gap, `0.4` partial with a major gap, `0.0` wrong or empty. Unprobed dimensions receive `-1` and keep their existing EMA.

### Mastery gate and termination

The first probe on a dimension seeds its EMA directly with that round's score. Later probes update it with `ALPHA = 0.4`:

```text
ema_new = (1 - alpha) * ema_prev + alpha * this_round_score
```

A session terminates as soon as one condition fires:

1. All four EMAs are `>= 0.80` for 2 consecutive rounds (`MASTERY_GATE_MET`).
2. Round count reaches 20 (`MAX_ROUNDS`).
3. You type `stop`, `quit`, or `enough` (`USER_STOPPED`).

### Files written in your working directory

| File | Owner | Purpose |
|---|---|---|
| `.learn-with-interview.db` | `lwi` | SQLite database holding sessions, concepts, and rounds |
| `.learn-with-interview-report-<slug>.md` | `lwi` | Final mastery summary and full transcript |

### CLI reference

The bundled `bin/lwi` script is added to `PATH` while the plugin is active. All commands print JSON to stdout, and mutating commands read JSON from stdin.

```text
lwi init <source> [--fresh]            # Create or resume a session
lwi set-concepts --session N           # Store extracted concepts (JSON on stdin)
lwi next-target  --session N           # Return weakest dim and up to 3 candidates
lwi score        --session N           # Record one round (JSON on stdin)
lwi status       --session N           # Return current session state
lwi stop         --session N           # Mark session USER_STOPPED
lwi report       --session N           # Write final markdown report file
```

Example `score` call (`-1` marks unprobed dimensions):

```bash
echo '{"concept":1,"dim":"recall","question":"What is X?","answer":"...",
       "critique":"...","recall":0.8,"reasoning":-1,"application":-1,"synthesis":-1}' \
  | lwi score --session 1
```

Edit the constants near the top of `bin/lwi` to change gate behavior:

```python
ALPHA = 0.4           # EMA smoothing factor
GATE = 0.80           # Required EMA per dimension
STREAK_NEEDED = 2     # Consecutive rounds at gate to terminate
MAX_ROUNDS = 20       # Hard cap
```

## Design notes

### Why externalize state to a CLI?

Keeping state inside LLM output forces the model to rewrite growing JSON every round, calculate EMAs in prose, redraw rubric tables, and compose long final reports. Over a 10-round session that spends roughly 5,000 output tokens on bookkeeping alone. Moving persistence, arithmetic, and formatting into `bin/lwi` cuts that to roughly 1,500 output tokens (about a 70% reduction) and shrinks `skills/start/SKILL.md` by about 45%:

- Claude sends an 8-line `score` payload instead of rewriting session state.
- `bin/lwi` emits the formatted `display` table for Claude to forward verbatim.
- `lwi report` builds the markdown transcript directly from SQLite in one pass.

### Why SQLite?

- Atomic round commits protect the session if interrupted mid-write.
- Indexed lookup by `source_hash` makes resume checks fast.
- Zero external dependencies beyond Python's standard library.

### Project structure

```text
learn-with-interview/
├── .claude-plugin/
│   ├── marketplace.json    # Local marketplace manifest
│   └── plugin.json         # Plugin metadata (name, version, author)
├── bin/
│   └── lwi                 # Python 3 stdlib CLI (SQLite + EMA)
├── skills/
│   └── start/
│       └── SKILL.md        # Socratic interview protocol
├── justfile                # Local install, update, status, validate recipes
└── README.md
```

## Development and license

Common `justfile` recipes (run `just --choose` for the interactive picker):

- `just install`: registers this checkout as a user-scope marketplace (`learn-with-interview-local`) and installs the plugin.
- `just update`: refreshes the local marketplace after edits to `SKILL.md` or `bin/lwi`.
- `just status`: lists registered marketplaces and installed plugins.
- `just validate`: runs `claude plugin validate` on this repository.
- `just uninstall`: removes the plugin and local marketplace entry.

License: `.claude-plugin/plugin.json` declares `"license": "MIT"`, though no standalone `LICENSE` file is present in the repository root.
