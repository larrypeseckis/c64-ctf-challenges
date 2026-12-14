# KEYSTREAM (Crypto, Medium)

The sysop encrypted a note with CIPHER-64 ("32-bit key, unbreakable") and then forgot the password. The program and the encrypted note are both on the disk.

**File:** `keystream.d64`

**Run it:** open the disk in VICE (`x64sc keystream.d64`). It loads and runs `CIPHER`. Or type:

    LOAD"CIPHER",8
    RUN

Type with Caps Lock off. The C64 shows your typing in capitals anyway.

**Flag format:** `C64CTF{...}`. The note tells you how to write it.

**Hint 1:** Encrypt a few different messages with the same password. What's the same every time?
**Hint 2:** With XOR, ciphertext XOR message = keystream.
**Hint 3:** The keystream comes from a linear feedback shift register. Linear means every output bit is an XOR of state bits.
**Hint 4:** 32 secret bits need at least 32 equations.
