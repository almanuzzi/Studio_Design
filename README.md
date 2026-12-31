# Studio Design

Interactive home-studio layout and acoustic planning sheet for a single room.

It’s a self-contained static webpage (`index.html`) for planning a room that needs to handle:
- Mixing / production (desk + 2 monitors)
- Instrument recording (upright piano, Hammond organ, amps)
- Podcast / voiceover

## What’s included

- `index.html` — interactive plan (editable measurements, draggable items, print-friendly layout)
- `home-studio-plan.pdf` — exported/printable PDF version
- `preview-top.png` — preview image

## Use

Open `index.html` directly in a browser, or serve the folder locally:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8765/`.

## Notes

- Default room/opening/furniture dimensions are **assumptions** and are editable in the page.
- This is a layout/acoustic planning aid, not structural, fire, electrical, or legal advice. Check lease, floor loading, ventilation/heater clearances, and local regulations before building.

## License

All rights reserved. See `LICENSE`.
