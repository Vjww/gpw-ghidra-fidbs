# gpw-ghidra-fids

> *These documents and the two databases were produced with the assistance of artificial intelligence. As with
> any generated work there may be mistakes. Each database was tested against the program it targets, and the
> testing described in the technical documents is enough to treat the names as trustworthy. Where a result is
> uncertain or known to be wrong, the documents say so.*

Two Ghidra **Function ID (FID) databases** that name the C runtime functions inside **Grand Prix World**'s
executables. Each is built for one program and one set of libraries: attach the right one, set one analyzer
option, analyse twice, and hundreds of runtime functions get real names (`__output`, `_fread`, `_qsort`,
`_malloc`, ...) in place of `FUN_xxxxxxxx`.

## Which database for which program

| Program | Database | Built from | How to use it | How it was made |
|---|---|---|---|---|
| `gpw.exe` (version 1.01b) | `fidb/libc_vc20_x86.fidb` | Visual C++ 2.0 `LIBC.LIB` | [README_GPW.md](README_GPW.md) | [README_TECHNICAL_GPW.md](README_TECHNICAL_GPW.md) |
| `gpwxp.exe` (the Windows XP rebuild of version 1.00) | `fidb/libc_libcd_vc50sp3_x86.fidb` | Visual C++ 5.0 SP3 `LIBC.LIB` **and** `LIBCD.LIB` | [README_GPWXP.md](README_GPWXP.md) | [README_TECHNICAL_GPWXP.md](README_TECHNICAL_GPWXP.md) |

The two executables were built with different tools. `gpw.exe` has linker version 2.50 (built July 2000) and
`gpwxp.exe` has linker version 5.10 (built June 2002), and each links a different C runtime. A database matches
only its own library, so use the one for your program.

The name of the second file says what it holds. `gpwxp.exe` contains code from both the release runtime
(`LIBC.LIB`) and the debug runtime (`LIBCD.LIB`), so the database is built from both.

## At a glance

| | `gpw.exe` | `gpwxp.exe` |
|---|---|---|
| Database | `libc_vc20_x86.fidb` | `libc_libcd_vc50sp3_x86.fidb` |
| Instruction Count Threshold | **2.0** | **6.0** |
| Analysis passes | 2 | 2 |
| Functions named | about 260 | 422 |
| Where they are | `0x0067C000` to `0x0068B000` | mostly `0x00624520` to `0x0063E1F0` |
| How accurate | 238 of 240 known library functions correct, none wrong | 354 of 358 known library functions in the runtime correct, none wrong. Ten of the game's own functions are also given library names, which are false matches and should be ignored |

For both programs, import the executable without analysing it, attach the database, make it the **only** active
database, set the threshold, analyse, analyse a second time, and save. The guides give the steps and the names
and addresses to check.

## What is in this repository

| File | What it is |
|---|---|
| `fidb/libc_vc20_x86.fidb` | the database for `gpw.exe` |
| `fidb/libc_libcd_vc50sp3_x86.fidb` | the database for `gpwxp.exe` |
| `README_GPW.md`, `README_GPWXP.md` | how to use each database |
| `README_TECHNICAL_GPW.md`, `README_TECHNICAL_GPWXP.md` | how each database was made, what it contains, what it was tested against and its limits |

The game executables are **not** included.

## What this is not

It does not decompile or rename the game's own functions, and it does not identify other libraries or
technologies in the program (for example the Windows and DirectX interfaces). Each database is for the C
runtime that was linked into its program.

## Licence and provenance

The databases hold function hashes and names derived from Microsoft's Visual C++ 2.0 and Visual C++ 5.0 (Service
Pack 3) runtime libraries. They hold no program code from those libraries. The game executables are separate
copyrighted works and are not part of this repository. This repository has no licence. Without one, all rights
stay with the author: GitHub's terms let others view and fork a public repository, but nothing here grants
permission to reuse or redistribute it.

This project is not affiliated with, endorsed by or connected to Microsoft or the owners of Grand Prix World.
Product names are used only to identify what the databases apply to.
