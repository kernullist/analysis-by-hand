# analysis-by-hand

Hands-on security analysis courses for beginners who want to learn to do it themselves, not just ask an AI.

AI tools can now disassemble, decompile and summarize a binary in seconds. That helps, but to understand what they found, to tell when they are wrong, and to keep going when they get stuck, you still need to know how to do the analysis yourself. This repository collects beginner-friendly course material for exactly that: slides you can follow step by step, real samples, and labs you do by hand.

## Courses

| Folder | Course | Level | Tools |
|---|---|---|---|
| [PE](PE/) | x64 PE Static Analysis with Ghidra + ghidrasql (parts 1 and 2), x64 PE Dynamic Analysis with x64dbg (part 3) | Beginner | Ghidra 12.1.2, ghidrasql 0.0.8, x64dbg, ScyllaHide |

More courses will be added over time.

## PE: x64 PE analysis with Ghidra, ghidrasql and x64dbg

Three slide decks for people who have never opened a disassembler. Part 1 starts from zero. Part 2 builds on it and follows four real binaries to the end: a Go crackme, a ransomware sample, a tampered crypto miner and a vulnerable kernel driver. Part 3 runs four of those samples in a debugger and checks, with real register and memory values, what parts 1 and 2 read statically. Every step has a screenshot, and every lab starts with a goal and success criteria and ends with self-check questions. Answers are in the appendix of each deck.

### Part 1: the basics (106 slides)

| Section | Topic | Sample |
|---|---|---|
| 1 | Ghidra basics: projects, auto-analysis, strings, XREFs, renaming, struct recovery, checking your work against the PDB | `track5_3.exe` |
| 2 | A real dropper: rebuilding its behavior from imports, XREFs and strings | `Dropper.Z0F`, `Malware.Z0F` |
| 3 | ghidrasql: querying and changing Ghidra's analysis with SQL, live link to the Ghidra GUI | `track5_3.exe`, `Dropper.Z0F` |
| 4 | Type recovery for a C++ DLL, then a UPX-packed crackme: unpacking, XOR-hidden strings, anti-debugging, the serial check | `DLL.dll`, `RunDLL.exe`, `CrackMe_By_InDuLgEo_V1.exe` |

- Slides: [x64 PE Static Analysis with Ghidra + ghidrasql (English).pdf](PE/x64%20PE%20Static%20Analysis%20with%20Ghidra%20%2B%20ghidrasql%20(English).pdf)

### Part 2: in practice with languages, crypto, open source and drivers (109 slides)

Part 2 assumes you have done part 1. Lab numbers continue from part 1, so they start at 5. Each lab is solved twice: first by hand in the Ghidra GUI, then by asking the same questions in SQL with ghidrasql, so you can reuse the queries on your next sample.

| Lab | Topic | Sample |
|---|---|---|
| 5 | Languages: telling Go, Rust and C++ apart, reading only package `main` of a Go crackme, inverting its XOR + Base64 check and decrypting the flag image | `checksum.exe` (FLARE-On 11 #2), warm-ups `track7_3.exe` (C++), `track8_main.exe` (Go), `track9_3.exe` (Rust) |
| 6 | Ransomware crypto: recognizing ChaCha20 by its constants and rotate amounts, finding how RSA is misused, decrypting the file | `flareon.exe`, `SuspiciousFile.txt.Encrypted` (FLARE-On 9 #9) |
| 7 | Open source as a map: lining up a tampered cpuminer-multi against its upstream source to find the added code (volume serial number, poisoned SHA-256, RC4) | `ToxicMiner.exe` (FLARE-On 13 #4) |
| 8 | A kernel driver and a patch diff: DriverEntry, the IOCTL dispatch, a stack overflow and an arbitrary write, then the fixed build with Version Tracking and SQL | `HEVD_vulnerable.sys`, `HEVD_secure.sys` (HEVD v3.00) |

- Slides: [x64 PE Static Analysis with Ghidra + ghidrasql - Part 2 (English).pdf](PE/x64%20PE%20Static%20Analysis%20with%20Ghidra%20%2B%20ghidrasql%20-%20Part%202%20(English).pdf)

### Part 3: dynamic analysis with x64dbg (107 slides)

Part 3 assumes parts 1 and 2. Lab numbers continue, so they start at 9, and every sample is one you already know from a static lab. Static analysis says where to look; the debugger shows which values are really there. Each lab also has SQL steps that turn addresses picked in Ghidra into ready-to-paste x64dbg breakpoint commands (`bp module:$RVA`), so ASLR never gets in the way.

| Lab | Topic | Sample |
|---|---|---|
| 9 | First steps in a debugger: the system and entry breakpoints, module base and RVA, arguments in RCX/RDX/R8/R9, the return address and shadow space, a real crash traced back through the call stack to swapped `strncpy_s` arguments, fixed with a conditional breakpoint | `track5_3.exe` (part 1, lab 1) |
| 10 | Unpacking and anti-debugging: a TLS callback, finding the OEP with the tail jump and the ESP trick, dumping with Scylla, rebuilding the IAT and making the dump run with ASLR off, three `IsDebuggerPresent` bypasses (return value, PEB, ScyllaHide), attaching, and reading the serial at `strcmp` | `CrackMe_By_InDuLgEo_V1.exe` (part 1, lab 4) |
| 11 | A Go binary and a memory dump: attaching at an input prompt, Go's register ABI (strings, slices and errors in several registers, R14 = g), saving the decrypted picture straight from memory with `savedata`, and why a debugger alone cannot find this answer | `checksum.exe` (part 2, lab 5) |
| 12 | Catching a ransomware key: one dummy file, a breakpoint on the ransom-note function first, the 48-byte ChaCha20 key block (32-byte key, 4-byte counter, 12-byte nonce) at the cipher call, decrypting your own file, and why that key cannot open the challenge file (the part 2 RSA flaw can) | `flareon.exe` (part 2, lab 6) |

- Slides: [x64 PE Dynamic Analysis with x64dbg - Part 3 (English).pdf](PE/x64%20PE%20Dynamic%20Analysis%20with%20x64dbg%20-%20Part%203%20(English).pdf)

### Samples

The samples for all three parts are not stored in this repository. Download them from the original sources listed in [PE/SAMPLES.md](PE/SAMPLES.md) and check their SHA-256 hashes.

### What you need

- A Windows 10/11 x64 virtual machine
- JDK 21 or later (64-bit)
- [Ghidra 12.1.2](https://github.com/NationalSecurityAgency/ghidra/releases)
- [ghidrasql](https://github.com/0xeb/ghidrasql) 0.0.8 for part 1 sections 3 and 4, all of part 2, and the part 3 SQL steps, which reuse the part 1 and 2 Ghidra projects (building it needs Git and Visual Studio 2022 with the "Desktop development with C++" workload)
- [UPX](https://github.com/upx/upx/releases) for the unpacking step in part 1 section 4 and the lab 10 prepare step in part 3 (the slides use 5.2.0)
- [7-Zip](https://www.7-zip.org/) to extract the FLARE-On challenge archives in part 2
- Python 3 for the lab 6 decryption step and the part 3 scripts (lab 10 and lab 12)
- For part 3: [x64dbg](https://github.com/x64dbg/x64dbg/releases) (snapshot 2026-05-27) and [ScyllaHide](https://github.com/x64dbg/ScyllaHide/releases) v1.4. Download links, hashes and the plugin folder setup are in [PE/SAMPLES.md](PE/SAMPLES.md#tools-used-in-the-slides)
- Optional, for the part 2 homework: Go (decrypting the lab 5 flag image yourself) and a C compiler (the lab 7 brute force)

## Safety

1. Work inside a virtual machine and take a snapshot first.
2. **Parts 1 and 2 never run the samples.** `Dropper.Z0F` and `Malware.Z0F` are teaching samples, but their code really downloads and runs files. `flareon.exe` really encrypts the `*.EncryptMe` files given on its command line.
3. **Part 3 runs only four samples, only in the VM, with the network host-only or disconnected:** `track5_3.exe`, `CrackMe_By_InDuLgEo_V1.exe`, `checksum.exe`, and `flareon.exe` with a single dummy `test.EncryptMe` as its only argument. Set the breakpoint on its ransom-note function before the first run and terminate there, so `HOW_TO_DECRYPT.txt` never reaches the Desktop. `Dropper.Z0F`, `Malware.Z0F`, `ToxicMiner.exe` and HEVD are never run in any part.
4. **Never install or load the HEVD drivers.** HEVD is vulnerable on purpose: once it is loaded, anyone on that PC can gain kernel privileges. Lab 8 is static analysis only.
5. The `.Z0F` extension is there so nobody runs them by double-clicking. Do not rename them to `.exe`.
6. Keep PDB files out of the sample folders. Ghidra and x64dbg load a matching PDB from the same folder automatically, and the exercise is gone.
7. Antivirus software may quarantine the samples. Exclude only your lab folder, and only inside the VM.

These courses are for learning defensive analysis. Use what you learn only on files you are allowed to analyze.

## Credits

- Samples: [Kaspersky xTraining RE101](https://github.com/KasperskyLab/xtraining-re101), [0xZ0F Z0FCourse_ReverseEngineering](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering) (AGPL-3.0), InDuLgEo's crackme on [crackmes.one](https://crackmes.one/crackme/6861509baadb6eeafb398de7), the [FLARE-On](https://flare-on.com/) challenges by the FLARE team (FLARE-On 9, 11 and 13), and [HackSys Extreme Vulnerable Driver](https://github.com/hacksysteam/HackSysExtremeVulnerableDriver) v3.00 (GPL-3.0). Each sample keeps its original license.
- Upstream source used as a map in lab 7: [cpuminer-multi](https://github.com/tpruvot/cpuminer-multi) by tpruvot (GPL-2.0).
- Tools: [Ghidra](https://github.com/NationalSecurityAgency/ghidra) (NSA, Apache-2.0), [ghidrasql](https://github.com/0xeb/ghidrasql) and [libghidra](https://github.com/0xeb/libghidra) by Elias Bachaalany, [x64dbg](https://github.com/x64dbg/x64dbg), [ScyllaHide](https://github.com/x64dbg/ScyllaHide) and [Scylla](https://github.com/NtQuery/Scylla) (GPL-3.0).

## Feedback

Found a mistake, or got stuck on a step? Please open an issue.
