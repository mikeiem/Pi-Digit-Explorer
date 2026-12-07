# π Digit Explorer

Compute up to 100 million digits of π in your browser, watch them stream across the screen, and explore them: search for your birthday, find the Feynman point, and see how often each digit appears.

**▶ Live demo: https://mikeiem.github.io/Pi-Digit-Explorer/**

It's one self-contained `index.html` file (HTML, CSS and JavaScript together), with nothing to install and no build step. Open the live link, or download the file and double-click it. Everything runs on your device; nothing is uploaded.

## How it works

- **Chudnovsky series with binary splitting**, using JavaScript `BigInt`. Each term adds about 14 digits.
- **Parallel Web Workers.** Big runs split the series across one worker per CPU core, compute √10005 by Newton's method in another worker at the same time, merge the pieces in pairs, and convert the result from binary to decimal in parallel.
- **Verified.** Ten extra guard digits are computed and dropped. The result is checked against reference digits stored in the page: digits 1–1,000, and the last ten digits at 1K, 10K, 100K, 1M, 10M, 20M, 30M, 50M and 100M. The page shows a clear PASS or FAIL.

Measured on a 20-thread desktop:

| Digits | Time |
|---|---|
| 1 million | about 0.4 s |
| 10 million | about 6 s |
| 100 million | about 70 s, using about 3 GB of memory |

### Why not a billion?

JavaScript `BigInt` in Chrome, Edge and Node (the V8 engine) is capped at 2³⁰ bits, about 323 million decimal digits. Chudnovsky's intermediate numbers are several times bigger than the answer, so a browser tops out around 100 million digits. A billion would need a hand-written big-number library (WebAssembly with NTT multiplication) and more memory than a browser tab allows. That's why the desktop VB.NET app uses GMP and disk storage for its 5 billion digits.

## Features

- **Digit stream:** digits fly across a lime-on-black screen, like the original VB.NET app, at 10 to 10 million digits a second. It has pause, restart, colour-per-digit and full screen. Big runs compute a quick 1-million-digit preview first, so the stream starts within a second.
- **Live progress:** each phase (series, √10005, merge, divide, convert) shows its own timer, plus a tile for each worker.
- **Search** any digit string, or pick your birthday in MMDDYY, DDMMYY or other formats, to see every position where it appears.
- **Digit viewer:** a virtualized, scrollable view that stays smooth at 100 million digits, with go-to-position and the **Feynman point** (six 9s at position 762) highlighted.
- **Digit frequency** bars with a χ² test.
- **Download** the digits as a `.txt` file.

## Controls

| Key | Action |
|---|---|
| `1` – `6` | Choose 1K, 10K, 100K, 1M, 10M or 100M digits |
| `C` | Compute π |
| `Esc` | Cancel a running computation · close help |
| `/` or `S` | Search box |
| `N` / `Shift`+`N` | Next / previous match |
| `F` | Jump to the Feynman point |
| `G` | Go to a position |
| `V` | Focus the digit viewer (then arrows, PgUp/PgDn, Home/End) |
| `D` | Download the digits |
| `P` | Pause / play the stream |
| `[` / `]` | Stream slower / faster |
| `R` | Restart the stream |
| `K` | Colour each digit |
| `M` | Calm mode |
| `Z` | Full screen stream |
| `X` | Hide or show the stream, to give the digit list more room |
| `?` | Help |

If your device has **Reduce motion** turned on, the stream starts in calm mode and steps one page per second instead of scrolling.

The 100-million-digit preset needs a desktop or laptop with plenty of memory. Phones and tablets will probably run out of memory at that size.

**Safari, iPhone and iPad:** Safari's JavaScript engine (which every browser on iPhone and iPad uses) limits a single `BigInt` to about 1 million bits. Computing π to D digits needs numbers about 6.6 × D bits long, so there the page detects the limit and tops out at about **153,000 digits**; the bigger presets are turned off. Use Chrome or Edge on a computer for up to 100 million.

## About

This is a browser companion to my **VB.NET** app *PI-BillionDigits*, which computes 5 billion digits of π with GMP. The desktop app can't run in a browser, so this page brings the same idea (computing, verifying and streaming π) to any phone, tablet or computer.

See also: [Calculate π via Monte Carlo](https://mikeiem.github.io/CalculatePi-MonteCarlo/).

## License

[MIT](LICENSE)
