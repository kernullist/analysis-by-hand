# analysis-by-hand

Hands-on security analysis courses for beginners who want to learn to do it themselves, not just ask an AI.

AI tools can now disassemble, decompile and summarize a binary in seconds. That helps, but to understand what they found, to tell when they are wrong, and to keep going when they get stuck, you still need to know how to do the analysis yourself. This repository collects beginner-friendly course material for exactly that: slides you can follow step by step, real samples, and labs you do by hand.

## Courses

| Folder | Course | Level | Tools |
|---|---|---|---|
| [PE](PE/) | x64 PE Static Analysis with Ghidra + ghidrasql | Beginner | Ghidra 12.1.2, ghidrasql 0.0.8 |

More courses will be added over time.

## PE: x64 PE Static Analysis with Ghidra + ghidrasql

A 106-slide course for people who have never opened a disassembler. Every step has a screenshot, and every lab starts with a goal and success criteria and ends with self-check questions. Answers are in the appendix.

| Part | Topic | Sample |
|---|---|---|
| 1 | Ghidra basics: projects, auto-analysis, strings, XREFs, renaming, struct recovery, checking your work against the PDB | `track5_3.exe` |
| 2 | A real dropper: rebuilding its behavior from imports, XREFs and strings | `Dropper.Z0F`, `Malware.Z0F` |
| 3 | ghidrasql: querying and changing Ghidra's analysis with SQL, live link to the Ghidra GUI | `track5_3.exe`, `Dropper.Z0F` |
| 4 | Type recovery for a C++ DLL, then a UPX-packed crackme: unpacking, XOR-hidden strings, anti-debugging, the serial check | `DLL.dll`, `RunDLL.exe`, `CrackMe_By_InDuLgEo_V1.exe` |

- Slides: [x64 PE Static Analysis with Ghidra + ghidrasql (English).pdf](PE/x64%20PE%20Static%20Analysis%20with%20Ghidra%20%2B%20ghidrasql%20(English).pdf)
- Samples: not stored in this repository. Download them from the original sources listed in [PE/SAMPLES.md](PE/SAMPLES.md) and check their SHA-256 hashes.

### What you need

- A Windows 10/11 x64 virtual machine
- JDK 21 or later (64-bit)
- [Ghidra 12.1.2](https://github.com/NationalSecurityAgency/ghidra/releases)
- [ghidrasql](https://github.com/0xeb/ghidrasql) 0.0.8 for parts 3 and 4 (building it needs Git and Visual Studio 2022 with the "Desktop development with C++" workload)
- [UPX](https://github.com/upx/upx/releases) for the unpacking step in part 4

## Safety

1. Work inside a virtual machine and take a snapshot first.
2. **Never run the samples.** `Dropper.Z0F` and `Malware.Z0F` are teaching samples, but their code really downloads and runs files.
3. The `.Z0F` extension is there so nobody runs them by double-clicking. Do not rename them to `.exe`.
4. Keep PDB files out of the sample folders. Ghidra loads a matching PDB from the same folder automatically, and the exercise is gone.
5. Antivirus software may quarantine the samples. Exclude only your lab folder, and only inside the VM.

These courses are for learning defensive analysis. Use what you learn only on files you are allowed to analyze.

## Credits

- Samples: [Kaspersky xTraining RE101](https://github.com/KasperskyLab/xtraining-re101), [0xZ0F Z0FCourse_ReverseEngineering](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering) (AGPL-3.0), and InDuLgEo's crackme on [crackmes.one](https://crackmes.one/crackme/6861509baadb6eeafb398de7). Each sample keeps its original license.
- Tools: [Ghidra](https://github.com/NationalSecurityAgency/ghidra) (NSA, Apache-2.0), [ghidrasql](https://github.com/0xeb/ghidrasql) and [libghidra](https://github.com/0xeb/libghidra) by Elias Bachaalany.

## Feedback

Found a mistake, or got stuck on a step? Please open an issue.
