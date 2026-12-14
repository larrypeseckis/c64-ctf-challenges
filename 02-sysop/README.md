# SYSOP (Forensics, Medium-Hard)

A BBS sysop says they deleted a leaked file from the board's floppy. The directory backs them up.

**File:** `sysop.d64`

**Flag format:** `C64CTF{...}`

**Hint 1:** On a 1541, deleting a file and erasing it are not the same thing.
**Hint 2:** A file is a chain. Each 256-byte sector starts with the track and sector of the next one.
**Hint 3:** The C64 doesn't keep what's on screen in the same encoding it prints with.
**Hint 4:** Track 18 sector 0 has more room than it needs.

Useful references: the D64 format (sectors per track, directory entry layout, BAM layout) and the C64 screen code table.
