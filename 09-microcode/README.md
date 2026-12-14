# MICROCODE (Reversing, Hard)

A software locker from a cracking group's utility disk. Its author bragged that you can't patch
past it and you can't read the check, because the check doesn't run on the C64's own processor at all.

**File:** `microcode.d64`

**Run it:** `x64sc microcode.d64`, or `LOAD"MICROCODE",8` and `RUN`. Type the unlock code and press Return.

**Flag format:** `C64CTF{WORDS-JOINED-BY-HYPHENS}`. The locker shows the words for the right code.

**Hint 1:** Patching the final branch gets you a screen of noise. The message is decrypted with
the code you typed.
**Hint 2:** Look for a dispatcher: one byte is read, used as an index into two tables, and the
result is pushed and returned to.
**Hint 3:** The program the dispatcher runs isn't on the disk in readable form. Dump it from
memory once it has been decoded.
**Hint 4:** Write your own disassembler for it. Then make your own copy of the machine and
watch what it compares.
