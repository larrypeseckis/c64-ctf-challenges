# BORDERLINE (Graphics, Easy-Medium)

A little intro from a demo group nobody remembers. It says there's nothing to see here.

**File:** `borderline.d64`

**Run it:** open the disk in VICE (`x64sc borderline.d64`), then type:

    LOAD"BORDERLINE",8
    RUN

**Flag format:** `C64CTF{...}`. The C64 can't display curly braces, so add them when you submit.

**Hint 1:** The intro is showing you one sprite. The VIC-II can show eight.
**Hint 2:** The border isn't just a frame. Anything behind it is covered.
**Hint 3:** If you can't see it, check what color it is.
**Hint 4:** VICE's monitor (Alt+H) can read and write the VIC-II registers at `$D000`-`$D02E` while the intro runs.
