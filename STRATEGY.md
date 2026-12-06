# Strategy — Draw the Cutest Puppy

## Goal
One program, standard library only, that draws a cute puppy with code
and writes a 1024x1024 PNG to `/output/entry.png`. No photo, no traced
artwork, no network, no randomness: the same run always draws the same pup.

## Approach — a tiny pure-Python scanline rasteriser
`main.py` implements its own rasteriser on top of Pillow-free stdlib
drawing: ellipses, rotated ellipses, polygons and soft alpha blends,
composited back to front on a 1024x1024 canvas.

## Composition (why it reads as "aww" at first glance)
- **Proportions:** oversized head, huge glossy eyes with double
  highlights (the eyes alone fill a third of the face), tiny paws,
  floppy brown ears — the classic cute-puppy silhouette.
- **Face:** tongue-out smile, blush marks, small dark nose; the smile
  and blush sell the charm before any detail is read.
- **Signature:** a coral polka-dot bandana around the neck, warm cream
  background with a soft ground shadow, hearts and sparkles framing
  the pup without cluttering it.
- **Palette:** warm golden fur, brown ears, coral bandana, cream
  background — warm, soft, high contrast where it matters (eyes).

## Verification
- Output validated in-program: 1024x1024 PNG, under the 1 MiB gate.
- Deterministic: repeated runs produce byte-identical PNGs.
- Runs in ~0.4 s with Python 3.13, standard library only.
