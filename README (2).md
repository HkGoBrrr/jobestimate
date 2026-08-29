# Estimate Builder

A printable job estimate that runs entirely in your browser. No account,
no server, no email.

Open `index.html` and start typing. Your company details and line items are
saved in that browser's local storage. Nothing is uploaded, because there is
nowhere to upload it to.

## Use it

- **Locally** — download `index.html` and double-click it. That single file is
  the whole app.
- **Hosted** — put all four files on GitHub Pages or any static host.
- **On a phone** — hosted, it installs to the home screen and runs offline,
  which is the point: job sites have bad signal.

## What it does

- Edit the document directly — no form on one side and a preview on the other
- Your logo, company name, license number, and tax rate remembered after the first time
- Per-line tax toggle, so materials can be taxed while labor isn't
- Discount and deposit accept either a flat amount or a percentage — type
  `150` or `10%`. The balance due works itself out.
- **Duplicate** carries the line items into a new estimate with a fresh number and date
- Type in a description and past line items are suggested
- **Save as PDF** uses the browser's own print-to-PDF, so page breaks and fonts are correct
- **Export / Import** a JSON file to back up or move between devices
- Change the word *Estimate* to *Quote*, *Proposal*, or *Invoice* — it's just text

## Files

| File | Why it exists |
|---|---|
| `index.html` | The entire app. Works alone. |
| `sw.js` | Offline cache. Only runs when hosted over http(s). |
| `manifest.json` | Lets the browser install it as an app. |
| `icon-192.png`, `icon-512.png` | Home screen icons. |

Browsers refuse to register a service worker from an inline blob, and `file://`
pages have no service worker at all — so offline install genuinely needs its own
file. Delete the last four and `index.html` still works, minus the install.

## Privacy

There is no back end, no analytics, no fonts or scripts loaded from anywhere.
Everything lives in `localStorage` under a single key. **Reset all** deletes it.
Clearing your browser data deletes it too, so export a backup if an estimate matters.

## Limits, honestly

- Tax is a flat rate applied to lines you mark. It does not know your
  jurisdiction's rules — you decide what's taxable.
- A discount reduces the taxable portion proportionally. If your local rules
  say otherwise, discount the line items instead.
- One estimate at a time. Duplicate, export, or print to keep a record.
- Logos are stored inline, so keep them under 800 KB.

## Contributing

It's one file. Edit it, open it, see if it worked. Pull requests welcome —
please keep it dependency-free and buildless.

## License

MIT
