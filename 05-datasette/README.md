# DATASETTE (Signals, Medium)

A cassette from a 1980s copy party, digitized pulse by pulse. The label says side A has one program on it.

**File:** `datasette.tap`

**Run it:** `x64sc datasette.tap` loads and runs it for you: VICE types `LOAD`, presses PLAY and then `RUN`s the program.
To do it by hand instead, attach the tape (File > Attach tape image), type `LOAD`, press PLAY in VICE's datasette controls, and type `RUN` when it's done.

Loading from tape takes a while, so turn on warp mode (Alt+W) if you're impatient.

**Flag format:** `C64CTF{...}`

**Hint 1:** A `.tap` file is just a list of pulse lengths. The format (`C64-TAPE-RAW`) is documented.
**Hint 2:** `LOAD` stops reading at the end of the first recording. The tape doesn't stop there.
**Hint 3:** Count how often each pulse length occurs.
**Hint 4:** Bits are usually sent most significant first.
