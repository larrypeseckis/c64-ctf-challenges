# PEEK & POKE (Reversing, Easy-Medium)

A 1983 "secure terminal" was recovered from a basement floppy. It wants a password.

**File:** `peekpoke.d64`

**Run it:** open the disk in VICE (`x64sc peekpoke.d64`), then type:

    LOAD"PEEKPOKE",8
    RUN

Type the password with Caps Lock off. The C64 shows it in capitals anyway; Shift+letter types a graphics character instead.

**Flag format:** `C64CTF{PASSWORD}` (the C64 can't display curly braces, so add them when you submit).

**Hint 1:** `strings` will lie to you.
**Hint 2:** The program is 6502 machine code that starts right after a one-line BASIC stub (`SYS 2061`).
**Hint 3:** VICE's monitor (Alt+H) can disassemble (`d 080d`) and set breakpoints (`break`).
