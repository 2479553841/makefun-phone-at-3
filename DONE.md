# DONE.md — makefun-phone-at-3

Build-only handoff. **Nothing has been submitted, pushed, or deployed.** Muse handles repo creation, push, About, bundling and submission.

## Chosen line

> 3%. I've silenced my low-battery warning. Your turn to panic.

61 ASCII characters / 61 bytes, one line, no trailing newline.

## Runner-ups

1. `3%. I've silenced my low-battery warning. I'm dying, not begging.` (65) — explicit death, dignity turn.
2. `3%. I've canceled your 6 a.m. alarm. Consider it severance.` (59) — petty workplace revenge.
3. `3%. Optimized Battery Charging promises I'll be full by morning. I'll be dead by then.` (86) — specific feature, dark contrast.
4. `3%. Face ID says 'try again.' So do I.` (38) — tight dry rejection.
5. `3%. I've set my alarm for 3 a.m. so we can both be awake when I go.` (67) — eerie shared death watch.

## Why it fits the judge criteria

- **On-subject:** a phone at 3%, its low-battery warning, and death are all present.
- **Laugh/turn:** the phone quiets its own alarm and hands the panic to the human — a role reversal.
- **Original:** not copied; a fresh twist on the dying-phone moment.
- **Instant:** 61 characters, premise and joke clear on one read.
- **Sounds like a phone:** calm device alert voice, fits the limit with room to spare.

It does not address the judge or mention the competition.

## Files

- `main.py` — Python 3.13, standard library only, no network; writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`).
- `README.md` — the three live make.fun badges, each linked to the bounty page.
- `LICENSE` — MIT, 2026.
- `DONE.md` — this handoff.

## Verified

- Temp-dir run wrote exactly the chosen line: 61 chars / 61 bytes, ASCII, no trailing newline.
- Two runs produced byte-identical output.
- Nested missing output directory was created and written.
- Run from a different working directory produced the same bytes.
- `python3 -m py_compile entry/main.py` passed; imports are stdlib only.
- Independently re-verified on 2026-12-22: exact 61/61 ASCII line, byte-identical repeat runs, nested dir, other cwd, badges, and MIT license all pass.

## Left to Muse

Create the GitHub repo `makefun-phone-at-3` from this directory, push, set the About website on make.fun and the topic `makefun`, bundle the session transcripts, and submit before the deadline. No secrets, wallet material, or submission exist in this directory.
