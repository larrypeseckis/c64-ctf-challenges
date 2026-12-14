# BACKROOM (Pwn, Medium)

A 1986 bulletin board is still answering calls. The sysop is out, and the sysop console stays locked unless you're them. Anyone can leave a message in the mailbox, though.

**File:** `backroom.d64`

**Run it:** open the disk in VICE (`x64sc backroom.d64`), then type:

    LOAD"BACKROOM",8
    RUN

Type with Caps Lock off. The C64 shows your typing in capitals anyway.

**Flag format:** `C64CTF{KEY}`. The sysop console prints the key. The C64 can't display curly braces, so add them when you submit.

**Hint 1:** The mailbox holds 64 bytes. What stops you sending more?
**Hint 2:** Sixty times a second, the C64 jumps through an address it keeps in RAM.
**Hint 3:** Your code runs in the middle of an interrupt. When it's done, hand the CPU to the KERNAL's own interrupt routine, or the keyboard stops working.
**Hint 4:** An address is two bytes. Don't let an interrupt find only one of them changed.
