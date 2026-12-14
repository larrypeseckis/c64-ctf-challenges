# HOPSCOTCH (Pwn, Hard)

The sysop is out, but the board still takes messages. The sysop-only area is in there too. Nothing
on the menu leads to it.

**File:** `hopscotch.d64`

**Run it:** `x64sc hopscotch.d64`, or `LOAD"HOPSCOTCH",8` and `RUN`. Type a message and press Return.

**Flag format:** `C64CTF{WORDS-JOINED-BY-HYPHENS}`. The sysop area shows the words.

**Rules of the game:** the exploit has to be typed on the C64 keyboard, as one message. Setting
memory or registers in the monitor doesn't count. Use the monitor to look, not to touch.

**Hint 1:** Where does the message buffer live? What's right above it?
**Hint 2:** You can only type characters from `$20` to `$5F`. Which addresses can you reach with those?
**Hint 3:** Not everything the program runs is where it was loaded.
**Hint 4:** On the 6502, `RTS` jumps to the address on the stack plus one. Small routines that
end in `RTS` can be strung together.
