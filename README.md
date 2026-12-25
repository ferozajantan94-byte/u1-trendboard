# U1 TrendBoard — live print-farm board for four toolheads

![U1 TrendBoard cover](cover.png)

A lightweight, local-first web board designed for the **Snapmaker U1**.
Four toolheads create four streams of state at once — which head is active,
which filament and colour sits in each slot, how far the job has progressed,
and what is queued next. TrendBoard turns that into one glanceable screen,
readable from across the room and on a phone.

## What it shows

- **Four toolhead cards** — slot, material, colour swatch and remaining
  filament, with a low-filament warning before a job fails.
- **Live job progress** — percentage, layer, time left and the next
  tool change.
- **Queue board** — upcoming jobs flagged when a colour/material they need
  is missing or running low.
- **Trending-models strip** — what makers are printing this week, queueable
  with the colours already loaded.

## Run the prototype

No build step, no dependencies:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a browser. The prototype simulates live printer
state (progress, layers, clock) so the layout and interactions can be judged
without hardware.

## Roadmap with a sponsored U1

1. **Week 1–2** — connect to real U1 state; verify toolhead/filament reporting.
2. **Week 3–4** — live multi-colour job tests, queue-blocking rules, phone layout.
3. **Week 5–6** — public release, documentation and a demo video.

## Why

Owners of a four-toolhead printer lose jobs to wrong-slot and missing-colour
mistakes. One board for the exact thing that makes the U1 special prevents
that — especially for small print farms and creators running batch jobs.

## License

MIT. Built by arsyilla (Indonesia) for the Snapmaker Innovation Fund Phase 2,
U1 Hardware Sponsorship track.
