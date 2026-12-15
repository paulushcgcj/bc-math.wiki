# Presentation — the ministry pitch deck

The reveal.js deck proposing BC Math Studio, plus its printed handout. Everything the deck
claims is backed by the code repo and the pages of this wiki.

## Files (in the wiki repo tree)

| File | What |
|---|---|
| [`presentation/presentation.html`](https://github.com/paulushcgcj/bc-math.wiki/raw/main/presentation/presentation.html) | The reveal.js deck (self-contained; vendored reveal lives beside it) |
| [`presentation/handout.pdf`](https://raw.githubusercontent.com/paulushcgcj/bc-math.wiki/main/presentation/handout.pdf) | 4-up printed handout (PDF renders directly in your browser) |
| `presentation/assets/` | Screenshot evidence used in the deck (screen + print captures) |

## Viewing the deck

GitHub serves `.html` as plain text from raw URLs, so to present it:

```bash
git clone https://github.com/paulushcgcj/bc-math.wiki.git
cd bc-math.wiki/presentation
python3 -m http.server 8020        # → http://localhost:8020/presentation.html
```

Or just download `presentation/` as a ZIP from the repo tree and open `presentation.html` —
it references only relative paths.

## Deck contents (summary)

1. The 9 pm problem — why this exists
2. Live proof — real sheets, real prints (`assets/` captures)
3. The content engine — curriculum-grounded, scalable to K–12
4. Privacy & licensing posture — zero data, zero marks, zero fight
5. The ask — a conversation, not a procurement

See [Home](Home.md) for the project overview and [Content-Engine](Content-Engine.md) for the
pipeline behind the claims.
