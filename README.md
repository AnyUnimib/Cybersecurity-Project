# Vulnerability Assessment of Encrypted Archives using John the Ripper

**Any Das**

A hands-on password-cracking audit of an encrypted ZIP archive, comparing 4 distinct attack strategies (Dictionary, Targeted Wordlist, Mask, Incremental Brute-force) with **John the Ripper** to measure how much attacker knowledge actually matters versus raw compute.

## Why this project

The common assumption is "brute force eventually cracks anything, so the real defense is just a strong password." That's true, but it hides the more useful question: **how much does attacker knowledge shrink the time-to-crack, even for a password that's already weak?** Rather than running one attack and reporting a number, this project deliberately isolates 4 different attacker positions — knows nothing, knows something about the target, knows the password structure, and has unlimited compute — to measure that gap directly.

## Setup

- **Target:** a password-protected ZIP (`test.zip`) containing a text file, secured with a deliberately weak **5-digit numeric password** (`34567`) — simulating a common real-world user security flaw.
- **Tool:** John the Ripper 1.9.0-jumbo-1 (Windows 64-bit, official Openwall build).
- **Approach:** ZIP files aren't directly crackable by JtR — the archive first has to be converted into a hash JtR can work with, via the bundled `zip2john` utility (`zip2john.exe test.zip > hash.txt`).

## Attack Methods Compared

| Method | Attacker knowledge assumed | Command | Time to crack |
|---|---|---|---|
| **A — Dictionary** | None (generic wordlist) | `john.exe hash.txt` | 33s |
| **B — Targeted Wordlist** | Partial victim profiling (password included in a custom candidate list) | `john.exe --wordlist=list.txt hash.txt` | ~0s (instant) |
| **C — Mask Attack** | Password *structure* known (5 digits) | `john.exe --mask=?d?d?d?d?d hash.txt` | ~0s (instant) |
| **D — Incremental Brute-force** | None, exhaustive search, no wordlist | `john.exe --incremental hash.txt` | 33s |

### A detail worth calling out
Method A's dictionary attack and Method D's pure incremental brute-force both took **exactly 33 seconds** — not a coincidence. Digging into the output showed that Method A's default wordlist (`password.lst`) didn't contain the password, so JtR silently fell back to incremental mode mid-run. Running Method D in isolation was effectively a **control test**, confirming 33 seconds is the actual baseline compute time for this password on this hardware — not an artifact of the dictionary attack's fallback behavior. That's the kind of detail that's easy to misreport if you only look at the final "cracked in 33s" output without checking *how* it got there.

### A troubleshooting note that turned out to matter
Re-running JtR against the same hash after a successful crack throws `"No password hashes left to crack"` — the tool caches results in `john.pot` and refuses to redo work it's already done. Understanding and clearing that cache (`del john.pot`) between each method was necessary to get a clean, independent timing for every attack — without it, methods B–D would have shown false "instant" results that were really just cache hits, not genuine cracks.

## Key Findings

- **Structure knowledge is worth more than dictionary size.** Once the password's format (5 digits) was known, the Mask attack collapsed the search space enough to crack it instantly — no dictionary needed at all.
- **Any prior knowledge of the target beats brute force by orders of magnitude.** The Targeted Wordlist attack (knowing the password was *somewhere* in a small candidate list) also cracked instantly, versus 33 seconds for either brute-force method.
- **Weak passwords fail regardless of the attack vector.** All 4 methods succeeded — the only variable was time, not whether the password could be cracked. Encryption strength didn't matter here; the password did.
- **Practical implication:** password policies should assume attackers often *do* have partial context (leaked patterns, target profiling, known formats) — a "random enough to avoid wordlists" password isn't sufficient if its structure is guessable. Length and character-class diversity close both the mask-attack and the brute-force gap simultaneously.

## Repository Structure

```
├── Vulnerability_Assessment_of_Encrypted_Archives.pdf   # Full write-up with methodology, commands, and terminal output
└── README.md
```

## Tools & Environment
John the Ripper 1.9.0-jumbo-1 (Windows, CLI) · zip2john · CMD

## What I'd improve next

- Repeat the comparison against a longer, alphanumeric password to see how the Mask attack's advantage scales (or disappears) as the search space grows.
- Script the full attack sequence (hash extraction → all 4 methods → timing capture) instead of running commands manually, so the comparison is reproducible end-to-end.
- Extend beyond ZIP to other common encrypted-archive formats (7z, RAR) to see whether the same relative attack-speed ranking holds.
