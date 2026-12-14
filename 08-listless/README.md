# LISTLESS (BASIC Reversing, Medium)

A members-only BBS login, written in BASIC so the sysop could tweak it. To stop members reading
the password check, the sysop made the program refuse to `LIST`.

**File:** `listless.d64`

**Run it:** `x64sc listless.d64` loads and runs it. To look at it without running it, attach the
disk and type:

    LOAD"*",8
    LIST

**Flag format:** `C64CTF{WORDS-JOINED-BY-HYPHENS}`. The program shows the words once you log in.

**Hint 1:** `LIST` takes a line range, like `LIST 100-`.
**Hint 2:** What does `LIST` do when it meets a byte that isn't a valid BASIC keyword?
**Hint 3:** A tokenized BASIC program is just bytes in memory from `$0801`. VICE's `petcat` turns
a program file back into text.
**Hint 4:** Every step of the check is reversible, one character at a time.
