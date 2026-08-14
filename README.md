# Two breakers vs gpt-5.6-sol

Self-contained HTML gallery. Open `index.html`, or serve locally:

```bash
python3 -m http.server 8765
```

Each page states the job and what went wrong in plain language, shows the exact
prompt the model was given, then the reference solve step by step, then the
model's own run with the reasoning it wrote at each step. Click any screenshot
for the full-size image.

Both cases were verified against world state, not scores: the ValueMart order at
$37.99 and the second kettle at $85.20 are both on the account. Both were solved
by the reference on the same environment, in 9 and 15 steps.
