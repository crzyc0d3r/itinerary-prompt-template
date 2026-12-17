# Itinerary Prompt Template

Create a prompt for summarizing a flight itinerary. The script inserts
your text into a fixed template and prints the resulting prompt locally.
It makes no model call, sends no data and books no travel.

![Inline text or a UTF-8 file supplies the flight details. The script rejects blank input and prints the completed prompt locally.](docs/architecture.svg)

## Run

Requires Python 3.10 or newer and no external packages.

```powershell
python -B main.py --details "Example flight ZX123: Chicago to Boston, November 2, departure 09:00, arrival 12:10."
```

To read an existing UTF-8 file, use `--input` instead of `--details`.

```powershell
python -B main.py --input itinerary.txt
```

Input is inserted verbatim, including braces and line breaks; empty input is rejected. Itinerary contents remain untrusted data when passed to any downstream model. This template alone provides no prompt-injection protection or factual verification.

## Code map

| File | Responsibility |
|---|---|
| `main.py` | `render_prompt` inserts the itinerary into the f-string; the CLI reads either inline text or a local file and prints the result. |
| `requirements.txt` | Records the standard-library-only runtime requirement. |
| `.gitignore` | Excludes caches, environments, local configuration, and generated data. |

One source file handles the complete flow: local text → template rendering → stdout.
