# Samples for the PE course

The samples are **not stored in this repository**. Download each one from its original source below, then check its SHA-256 hash before you use it.

All samples are Windows x64 PE files (PE32+): executables, plus two kernel drivers in part 2. Parts 1 and 2 use them for **static analysis only**. Part 3 runs four of them inside a virtual machine (see [Part 3](#part-3-labs-9-to-12)).

> **Warning:** `Dropper.Z0F` and `Malware.Z0F` are teaching samples, but their code really downloads and runs files. `flareon.exe` really encrypts files. `HEVD_vulnerable.sys` is vulnerable on purpose: never install or load it. Work inside a virtual machine. Never run any sample except the four part 3 samples, exactly as the part 3 slides describe.

The GitHub links below point to a fixed commit or release, so the files and hashes do not change if the source repository is updated.

- [Part 1 samples (labs 1 to 4)](#part-1-labs-1-to-4)
- [Part 2 samples (labs 5 to 8)](#part-2-labs-5-to-8)
- [Part 3 (labs 9 to 12): no new samples, plus tools and one dummy file](#part-3-labs-9-to-12)

## Part 1 (labs 1 to 4)

### Lab samples

| Lab | File | Download | SHA-256 | License |
|---|---|---|---|---|
| 1 | `track5_3.exe` | [Kaspersky xTraining RE101, Track 05](https://github.com/KasperskyLab/xtraining-re101/raw/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2005/track5_3.exe) | `39d74447634ca19efb165f12f1f0dc8adfdb42becee997f61fed3199725c8132` | No license stated; public training material by Kaspersky |
| 2 | `Dropper.Z0F` | [Z0FCourse, Chapter WIP - Malware](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%20WIP%20-%20Malware/Dropper.Z0F) | `b28a75cd5522584037bc61947d40c43d4434ae956b91338eb596913ba97055ed` | AGPL-3.0 |
| 2 | `Malware.Z0F` | [Z0FCourse, Chapter WIP - Malware](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%20WIP%20-%20Malware/Malware.Z0F) | `308dce953bd9a4bf4e220f27cc45c87476c799423972e9cf3886ccd0fadbbb39` | AGPL-3.0 |
| 3 | `DLL.dll` | [Z0FCourse, Chapter 6 - DLL](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%206%20-%20DLL/DLL.dll) | `8ca773eb955dddcef2cc91dd99dc5f83f32b8516b75d0e9c2299cb62be1d398b` | AGPL-3.0 |
| 3 | `RunDLL.exe` | [Z0FCourse, Chapter 6 - DLL](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%206%20-%20DLL/RunDLL.exe) | `2e638b41b126a035c1394f43a62e78800502501fe0961b05ce9a07ef6cb54cb1` | AGPL-3.0 |
| 4 | `CrackMe_By_InDuLgEo_V1.exe` | [crackmes.one: InDuLgEo's CrackMe_By_InDuLgEo_V1](https://crackmes.one/crackme/6861509baadb6eeafb398de7) | `cf93da2cdc4234e2c937823e97ecf869c0bfaaa875b1ef85aecd9dd475fafb8b` | Uploaded to crackmes.one by InDuLgEo (AoRE) |

#### Lab 4 download

1. Download the zip from the crackme page. The zip password is `crackmes.one`.
2. The zip (`crackme-by-indulgeo-v1.zip`, SHA-256 `b31398b7fc97e217559b42b733fc96589036b417f8a7820ee9b9f1f83f6ae12a`) contains `crackme-by-indulgeo-v1.rar`.
3. Extract `CrackMe_By_InDuLgEo_V1.exe` from the RAR and check its hash.

The file is packed with UPX. You unpack it yourself during lab 4, so do not download an unpacked copy.

### Answer key: PDBs and sources

The authors also publish debug symbols (PDB) and source code. Lab 1 uses `track5_3.pdb` to check your work. Use the rest only after you finish a lab, to compare against your own analysis.

| Lab | File | Download | SHA-256 |
|---|---|---|---|
| 1 | `track5_3.pdb` | [Track 05](https://github.com/KasperskyLab/xtraining-re101/raw/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2005/track5_3.pdb) | `e3e417097ab4efb7c49cf17eda1c49b57d809becc270f6236d6ea6b182af8219` |
| 1 | `track5_3.c` | [Track 05](https://github.com/KasperskyLab/xtraining-re101/blob/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2005/track5_3.c) | `0f39612cda94f482fccf6d5798fa75a243b53d8b3372d8e08eb7a9ed083cbcb3` |
| 2 | `Dropper.pdb` | [DebugFiles](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%20WIP%20-%20Malware/DebugFiles/Dropper.pdb) | `1169ea15525685b6b30d1f8e12eccc10246dec668254003030c945fb033cf8b0` |
| 2 | `Malware.pdb` | [DebugFiles](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%20WIP%20-%20Malware/DebugFiles/Malware.pdb) | `9e49d60e8db6ad5062a7f180baf6fe195a626a55ed050abe7471e98f71b45174` |
| 2 | `Dropper.cpp`, `Malware.cpp` | [SourceCode](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/tree/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%20WIP%20-%20Malware/SourceCode) | `f3d9fafbd6d6dc231fc0db5ce757f7b81342b8b8b33f187fe4e0a897e62d9aab`, `bb500c9244321e9583bf4032b749d832735ef6cbeaab22ebe48333a356ea9ba3` |
| 3 | `DLL.pdb` | [DebugFiles/DLL](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%206%20-%20DLL/DebugFiles/DLL/DLL.pdb) | `c6ee5205431ffa6eae510f67ae9f45c7d734c3a278aff5c996fc8e71d5db39a4` |
| 3 | `RunDLL.pdb` | [DebugFiles/RunDLL](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%206%20-%20DLL/DebugFiles/RunDLL/RunDLL.pdb) | `2bc186094659234d2e975d117f6df741bd3db09e559b8dc4e0c5882f267af6a6` |
| 3 | `DLL.h`, `DLL.cpp`, `RunDLL.cpp` | [DLL sources](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/tree/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%206%20-%20DLL) | `59aacd7b444a27e6f6ad77371655d0aaad02e6191171b41a9a2b7d927eb9dd6b`, `68071c9ed51c7cd348aa464ef84b34a5f24344d8ec6bc0b4f739fec9c6c1dbbe`, `161a97a66999e447f50a706faeb764fc0edad8ba38e4822bac40f2eb908a541f` |

## Part 2 (labs 5 to 8)

### Lab samples

| Lab | File | Download | SHA-256 | License |
|---|---|---|---|---|
| 5 | `checksum.exe` | [FLARE-On 11 challenges](https://flare-on.com/files/Flare-On11_Challenges.zip), inside `checksum.7z` | `9a08155ddcd2b88164a9661fa19c491e6e4f6331d8b17851497eaaca7d765580` | No license stated; public FLARE-On challenge |
| 5 | `track7_3.exe` | [Kaspersky xTraining RE101, Track 07](https://github.com/KasperskyLab/xtraining-re101/raw/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2007/track7_3.exe) | `93e72c053109fa3e57c8be2826d98825b46cb3ab6331eb1e2b9a0e2d03c7829c` | No license stated; public training material by Kaspersky |
| 5 | `track8_main.exe` | [Kaspersky xTraining RE101, Track 08](https://github.com/KasperskyLab/xtraining-re101/raw/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2008/Code%201/main.exe) (`Code 1/main.exe`, rename it to `track8_main.exe`) | `2e0ad0ef0f5a1a247a25f9bbb6eb2b0f72908f94fdbf26aa417c28462205d877` | No license stated; public training material by Kaspersky |
| 5 | `track9_3.exe` | [Kaspersky xTraining RE101, Track 09](https://github.com/KasperskyLab/xtraining-re101/raw/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2009/track9_3.exe) | `f18cb94666129f9809b4d34dd70de8d134a7fa26db4b3982e33d1f6f4104d551` | No license stated; public training material by Kaspersky |
| 6 | `flareon.exe` | [FLARE-On 9 challenges](https://flare-on.com/files/Flare-On9_Challenges.zip), inside `09_encryptor.7z` | `c9aabbac4cb7aa9bad44c57d86e20120d5b7516e9a3fc4c1c0bbbbab601bbc0d` | No license stated; public FLARE-On challenge |
| 6 | `SuspiciousFile.txt.Encrypted` | Same archive as `flareon.exe` | `469fd151afa6257826b8239fd7f2efd843aafad58c325c4f14decf3f836ef6c1` | No license stated; public FLARE-On challenge |
| 7 | `ToxicMiner.exe` | [FLARE-On 13 challenges](https://flare-on.com/files/Flare-On13_Challenges.zip), inside `FLARE-On_13/Challenges/4-ToxicMiner.7z` | `ee3a410dc86ea45a45c2aaedd071dd39b58035f066f8c9a134c93d4537a28a93` | No license stated; public FLARE-On challenge, built on [cpuminer-multi](https://github.com/tpruvot/cpuminer-multi) (GPL-2.0) |
| 8 | `HEVD_vulnerable.sys` | [HEVD v3.00 release](https://github.com/hacksysteam/HackSysExtremeVulnerableDriver/releases/download/v3.00/HEVD.3.00.zip), `driver/vulnerable/x64/HEVD.sys` | `bfa54bf396e0453c36afeb1b3a7a04e855532464440aa6b428e0a6308c8818f2` | GPL-3.0 |
| 8 | `HEVD_secure.sys` | [HEVD v3.00 release](https://github.com/hacksysteam/HackSysExtremeVulnerableDriver/releases/download/v3.00/HEVD.3.00.zip), `driver/secure/x64/HEVD.sys` | `61e37eb5070ad4a99c7b82df45e054ed928ffbe5af6e7002a4d02062825ab352` | GPL-3.0 |

#### FLARE-On downloads (labs 5 to 7)

1. Download the three zips from the links above. The zips have no password. Each challenge inside is a 7z archive with the password `flare`.
2. Extract the challenge archive with 7-Zip and check the hashes of the files inside.

| Zip | SHA-256 of the zip (December 2026) | Challenge archive | Files you need |
|---|---|---|---|
| `Flare-On11_Challenges.zip` | `fea8333f3fb72ef8429f638c0ba4206b9c433d9e027a184365cfbcc949f380da` | `checksum.7z` | `checksum.exe` |
| `Flare-On9_Challenges.zip` | `8a68663c5e26472cd041482779d3b1a456be2bef5010de12f91b98d29fd95635` | `09_encryptor.7z` | `flareon.exe`, `SuspiciousFile.txt.Encrypted` |
| `Flare-On13_Challenges.zip` | `ed7982b83c4923069e416e2a4ce3cd1947e4de99f37fbca7c826883b2fe991e7` | `FLARE-On_13/Challenges/4-ToxicMiner.7z` | `ToxicMiner.exe` |

The FLARE-On 13 zip also contains the official write-ups in `FLARE-On_13/Solutions`. Read `4_ ToxicMiner.pdf` only after you finish lab 7.

#### HEVD download (lab 8)

1. Download `HEVD.3.00.zip` (SHA-256 `9039dcc1ddff0714f218a02a08a05c480ebf252b82edcdc92e4e16762f133368`).
2. Both builds are called `HEVD.sys`. Copy `driver/vulnerable/x64/HEVD.sys` as `HEVD_vulnerable.sys` and `driver/secure/x64/HEVD.sys` as `HEVD_secure.sys`.
3. Put the two `HEVD.pdb` files in `_instructor`, not next to the drivers (see the answer key below).

Never install or load either driver. Lab 8 only reads them in Ghidra.

### Answer key: PDBs and sources

Lab 8 uses the PDB of the vulnerable build to check your work. Use the rest only after you finish a lab, to compare against your own analysis.

| Lab | File | Download | SHA-256 |
|---|---|---|---|
| 5 | `track7_3.pdb` | [Track 07](https://github.com/KasperskyLab/xtraining-re101/raw/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2007/track7_3.pdb) | `4e239d9055e3557ea98fae9ac64995815405cca3e5b8555fe7459e06f0d62381` |
| 5 | `track7_3.cpp` | [Track 07](https://github.com/KasperskyLab/xtraining-re101/blob/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2007/track7_3.cpp) | `ee3be8904d2702db4c446ab8283364766695ea37489cc8c69ed99c7bf511297b` |
| 5 | `main.go` (source of `track8_main.exe`) | [Track 08, Code 1](https://github.com/KasperskyLab/xtraining-re101/blob/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2008/Code%201/main.go) | `e4b9bb1f346615a845709f6fb974678ed62b4c6cf7d716b9aaddb84969b6e4d2` |
| 5 | `track9_3.pdb` | [Track 09](https://github.com/KasperskyLab/xtraining-re101/raw/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2009/track9_3.pdb) | `47c249d5e862ef6d8bdaf3145cfabcfb89d08991ae854c80039357952446cd2b` |
| 5 | `track9_3.rs` | [Track 09](https://github.com/KasperskyLab/xtraining-re101/blob/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2009/track9_3.rs) | `2714d3fac30dc4030a3df04faaa188be97e6915037ecdf5ea2b1668f7832a524` |
| 8 | `HEVD.pdb` (vulnerable) | `HEVD.3.00.zip`, `driver/vulnerable/x64/HEVD.pdb` | `7b952d86ef6971d0a21e3e20626f97780204b0211dc82cbd9ed5cb0eb2113ec9` |
| 8 | `HEVD.pdb` (secure) | `HEVD.3.00.zip`, `driver/secure/x64/HEVD.pdb` | `f8c3076f7a88cb14d6360d8dd9f100ed57da9268a07963b2efb3836b9cc1b7e7` |

## Part 3 (labs 9 to 12)

Part 3 needs **no new samples**. It runs four files you already downloaded for parts 1 and 2. Check their hashes again before you run them.

| Lab | File | From | SHA-256 |
|---|---|---|---|
| 9 | `track5_3.exe` | part 1, lab 1 | `39d74447634ca19efb165f12f1f0dc8adfdb42becee997f61fed3199725c8132` |
| 10 | `CrackMe_By_InDuLgEo_V1.exe` (the packed original) | part 1, lab 4 | `cf93da2cdc4234e2c937823e97ecf869c0bfaaa875b1ef85aecd9dd475fafb8b` |
| 11 | `checksum.exe` | part 2, lab 5 | `9a08155ddcd2b88164a9661fa19c491e6e4f6331d8b17851497eaaca7d765580` |
| 12 | `flareon.exe`, `SuspiciousFile.txt.Encrypted` | part 2, lab 6 | `c9aabbac4cb7aa9bad44c57d86e20120d5b7516e9a3fc4c1c0bbbbab601bbc0d`, `469fd151afa6257826b8239fd7f2efd843aafad58c325c4f14decf3f836ef6c1` |

The answer key for lab 9 is `track5_3.c` from the part 1 table: it shows the swapped `strncpy_s` arguments and why the port prints as -859045445.

### Tools used in the slides

| Tool | Download | File | SHA-256 |
|---|---|---|---|
| x64dbg snapshot 2026-05-27 | [x64dbg releases](https://github.com/x64dbg/x64dbg/releases) | `snapshot_2026-05-27_12-11.zip` | `d41966dfc5b435a372798245300ca0ab7bb8e48bdbf48512c6fb20fcca427697` |
| ScyllaHide v1.4 | [ScyllaHide releases](https://github.com/x64dbg/ScyllaHide/releases) | `ScyllaHide_2023-03-24_13-03.zip` | `edeb0dd203fd1ef38e1404e8a1bd001e05c50b6096e49533f546d13ffdcb7404` |
| UPX 5.2.0 | [UPX releases](https://github.com/upx/upx/releases/tag/v5.2.0) | `upx-5.2.0-win64.zip` | `b471ebf1b7f20f4a89150264ed9a008a2a5bfd247f3c6d1184a75bb59ca08f5d` |

Copy the three files in the ScyllaHide zip's `x64dbg\x64\plugins\` folder into x64dbg's `release\x64\plugins\`. The x64dbg zip has no `plugins` folder, so create it first. ScyllaHide starts with the "VMProtect x86/x64" profile, which already hides the debugger: switch it to **Disabled** at the start of lab 10.

UPX is only for the lab 10 prepare step, the same as part 1 lab 4: `upx -d -o CrackMe_By_InDuLgEo_V1.unpacked.exe CrackMe_By_InDuLgEo_V1.exe` keeps the packed file and writes the unpacked copy next to it, and the lab 10 SQL step reads that copy in Ghidra. In x64dbg, lab 10 always runs the packed original.

### The lab 12 dummy file

`flareon.exe` must only ever see one harmless file. Create it in PowerShell (two lines, CRLF endings, 140 bytes):

```powershell
New-Item -ItemType Directory -Force .\work\lab12 | Out-Null
Set-Content -Path .\work\lab12\test.EncryptMe -Encoding ascii -Value @(
  'analysis-by-hand part 3, lab 12.',
  'This is a harmless test file. If you can read this line after decryption, the key from memory was right.')
Get-FileHash .\work\lab12\test.EncryptMe -Algorithm SHA256
```

SHA-256 `2d543bc4f55dbe2d7b0d493ae52f8321674e8eba96d75c86ce3640f87e21680a`. Another hash usually means a byte order mark or different line endings: the file must be exactly 140 bytes.

## Folder layout used in the slides

Put the files in this layout. Keep the PDBs and sources in `_instructor`, never next to a sample: Ghidra loads a matching PDB from the same folder automatically.

```text
samples\
├─ lab1_track5_3\            track5_3.exe
├─ lab2_z0f_malware\         Dropper.Z0F, Malware.Z0F
├─ lab3_z0f_dll\             DLL.dll, RunDLL.exe
├─ lab4_crackme_indulgeo\    CrackMe_By_InDuLgEo_V1.exe (+ .unpacked.exe after you unpack it)
├─ lab5_languages\           checksum.exe, track7_3.exe, track8_main.exe, track9_3.exe
├─ lab6_encryptor\           flareon.exe, SuspiciousFile.txt.Encrypted
├─ lab7_toxicminer\          ToxicMiner.exe
├─ lab8_hevd\                HEVD_vulnerable.sys, HEVD_secure.sys
└─ _instructor\              PDBs and sources (answer key)
   ├─ lab1_track5_3\
   ├─ lab2_z0f_malware\
   ├─ lab3_z0f_dll\
   ├─ lab5_languages\        track7_3.pdb, track7_3.cpp, main.go, track9_3.pdb, track9_3.rs
   └─ lab8_hevd\
      ├─ vulnerable\         HEVD.pdb
      └─ secure\             HEVD.pdb
work\                        part 3 outputs (next to samples\)
└─ lab12\                    test.EncryptMe (the only file flareon.exe may touch)
```

## Checking a hash

In PowerShell:

```powershell
Get-FileHash .\samples\lab1_track5_3\track5_3.exe -Algorithm SHA256
```

The hash must match the tables above. Upper or lower case does not matter.
