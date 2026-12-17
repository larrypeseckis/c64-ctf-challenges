# C64 CTF

Ten capture-the-flag challenges for the Commodore 64. Each one is a 1541 disk image (`.d64`)
or a cassette tape image (`.tap`) that you run in an emulator.

> 📰 Featured in the [PWN | Hacker Community newsletter](https://pwnhackers.substack.com/p/top-stories-ai-hacks-hit-nasa-sony)
> (December 15, 2026) under Member projects.

| # | Challenge | Category | Difficulty |
|---|---|---|---|
| 01 | [PEEK & POKE](01-peek-and-poke/) | Reversing | Easy-Medium |
| 02 | [SYSOP](02-sysop/) | Forensics | Medium-Hard |
| 03 | [BACKROOM](03-backroom/) | Pwn | Medium |
| 04 | [BORDERLINE](04-borderline/) | Graphics | Easy-Medium |
| 05 | [DATASETTE](05-datasette/) | Signals | Medium |
| 06 | [KEYSTREAM](06-keystream/) | Crypto | Medium |
| 07 | [THIRD VOICE](07-third-voice/) | Audio | Medium |
| 08 | [LISTLESS](08-listless/) | BASIC Reversing | Medium |
| 09 | [MICROCODE](09-microcode/) | Reversing | Hard |
| 10 | [HOPSCOTCH](10-hopscotch/) | Pwn | Hard |

## Getting started
1. Install [VICE](https://vice-emu.sourceforge.io/), the standard C64 emulator. Use `x64sc`.
2. Open a disk: `x64sc peekpoke.d64`, or drag the `.d64` onto the VICE window.
3. At the `READY.` prompt, load and run the program:

       LOAD"PEEKPOKE",8
       RUN

   `LOAD"$",8` then `LIST` shows what's on a disk.
4. Tapes: `x64sc datasette.tap` loads and runs the tape for you. Each challenge's README says how to run it.

## Tips
- **Type with Caps Lock off.** The C64 shows letters in capitals anyway. Shift+letter types a
  graphics character, which the programs won't accept.
- **VICE's monitor is your debugger.** Open it with Alt+H. It can disassemble (`d 080d`), dump
  memory (`m 0400`), set breakpoints (`break`) and step through code.
- **Flags look like `C64CTF{...}`.** The C64 can't display curly braces, so when a challenge shows
  the flag words, add the braces yourself.
- **Some challenges need sound.** VICE plays audio by default. Check your volume.
- Each challenge's README has graded hints. Read them only as far as you need.

## Rules
Don't share flags or full solutions publicly while the CTF is running.
