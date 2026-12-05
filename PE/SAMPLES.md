# Samples for the PE course

The samples are **not stored in this repository**. Download each one from its original source below, then check its SHA-256 hash before you use it.

All samples are Windows x64 executables (PE32+). The course uses them for **static analysis only**.

> **Warning:** `Dropper.Z0F` and `Malware.Z0F` are teaching samples, but their code really downloads and runs files. Work inside a virtual machine and never run any sample.

The GitHub links below point to a fixed commit, so the files and hashes do not change if the source repository is updated.

## Lab samples

| Lab | File | Download | SHA-256 | License |
|---|---|---|---|---|
| 1 | `track5_3.exe` | [Kaspersky xTraining RE101, Track 05](https://github.com/KasperskyLab/xtraining-re101/raw/d38cd4fee11573e2075c41e8effef5656d3454d8/Track%2005/track5_3.exe) | `39d74447634ca19efb165f12f1f0dc8adfdb42becee997f61fed3199725c8132` | No license stated; public training material by Kaspersky |
| 2 | `Dropper.Z0F` | [Z0FCourse, Chapter WIP - Malware](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%20WIP%20-%20Malware/Dropper.Z0F) | `b28a75cd5522584037bc61947d40c43d4434ae956b91338eb596913ba97055ed` | AGPL-3.0 |
| 2 | `Malware.Z0F` | [Z0FCourse, Chapter WIP - Malware](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%20WIP%20-%20Malware/Malware.Z0F) | `308dce953bd9a4bf4e220f27cc45c87476c799423972e9cf3886ccd0fadbbb39` | AGPL-3.0 |
| 3 | `DLL.dll` | [Z0FCourse, Chapter 6 - DLL](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%206%20-%20DLL/DLL.dll) | `8ca773eb955dddcef2cc91dd99dc5f83f32b8516b75d0e9c2299cb62be1d398b` | AGPL-3.0 |
| 3 | `RunDLL.exe` | [Z0FCourse, Chapter 6 - DLL](https://github.com/0xZ0F/Z0FCourse_ReverseEngineering/raw/ee4b07095d6f81ba5e5c7e0b70f7cb39e3af83b1/FilesNeeded/Chapter%206%20-%20DLL/RunDLL.exe) | `2e638b41b126a035c1394f43a62e78800502501fe0961b05ce9a07ef6cb54cb1` | AGPL-3.0 |
| 4 | `CrackMe_By_InDuLgEo_V1.exe` | [crackmes.one: InDuLgEo's CrackMe_By_InDuLgEo_V1](https://crackmes.one/crackme/6861509baadb6eeafb398de7) | `cf93da2cdc4234e2c937823e97ecf869c0bfaaa875b1ef85aecd9dd475fafb8b` | Uploaded to crackmes.one by InDuLgEo (AoRE) |

### Lab 4 download

1. Download the zip from the crackme page. The zip password is `crackmes.one`.
2. The zip (`crackme-by-indulgeo-v1.zip`, SHA-256 `b31398b7fc97e217559b42b733fc96589036b417f8a7820ee9b9f1f83f6ae12a`) contains `crackme-by-indulgeo-v1.rar`.
3. Extract `CrackMe_By_InDuLgEo_V1.exe` from the RAR and check its hash.

The file is packed with UPX. You unpack it yourself during lab 4, so do not download an unpacked copy.

## Answer key: PDBs and sources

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

## Folder layout used in the slides

Put the files in this layout. Keep the PDBs and sources in `_instructor`, never next to a sample: Ghidra loads a matching PDB from the same folder automatically.

```text
samples\
├─ lab1_track5_3\            track5_3.exe
├─ lab2_z0f_malware\         Dropper.Z0F, Malware.Z0F
├─ lab3_z0f_dll\             DLL.dll, RunDLL.exe
├─ lab4_crackme_indulgeo\    CrackMe_By_InDuLgEo_V1.exe
└─ _instructor\              PDBs and sources (answer key)
   ├─ lab1_track5_3\
   ├─ lab2_z0f_malware\
   └─ lab3_z0f_dll\
```

## Checking a hash

In PowerShell:

```powershell
Get-FileHash .\samples\lab1_track5_3\track5_3.exe -Algorithm SHA256
```

The hash must match the table above. Upper or lower case does not matter.
