# Using the gpw.exe database

> *This document was written, and the database it describes was generated, with the assistance of artificial
> intelligence. There may be mistakes, but the database was tested enough to give a trustworthy result (see
> [README_TECHNICAL_GPW.md](README_TECHNICAL_GPW.md), section 5).*

A Ghidra **Function ID (FID) database** that names the C runtime functions inside **Grand Prix World**'s
`gpw.exe`. Load it, set one analyzer option, analyse twice, and about 260 functions of the program's C runtime
get real names (`__output`, `_fread`, `_qsort`, `_malloc`, `__write`, ...) in place of `FUN_xxxxxxxx`.

This page explains how to use the database. The overview is in [README.md](README.md). For how the database
was made, what it contains and its limits, see [README_TECHNICAL_GPW.md](README_TECHNICAL_GPW.md).

## In short

1. Import `gpw.exe` into Ghidra, but do not analyse it yet.
2. Attach `fidb/libc_vc20_x86.fidb` (Tools > Function ID).
3. Make it the only active database.
4. In Analysis > Auto Analyze, set the Function ID option **Instruction Count Threshold** to **2.0**.
5. Analyse, then analyse a second time, and save.

The sections below explain each step and what you should see.

## What you need

| | |
|---|---|
| Ghidra | 12.1.4 (tested). Other versions are untested. |
| The database | `fidb/libc_vc20_x86.fidb` (in this repository), SHA-256 `DA88D08F25BD93D768BFA35FB325E7F0F0128A329D2D65A9E1BF42744A5DC6F1` |
| The program | Your own copy of Grand Prix World's `gpw.exe`. It is **not** included here. |

The database was tested on the official version 1.01b of the game:

```
SHA-256  A3E39BE16790AAF525FA25478E62CE3411534C9649C9EE406606F16587BD3E8F
```

(In PowerShell: `Get-FileHash gpw.exe -Algorithm SHA256`.)

You do not need this exact file. The database recognises the Visual C++ 2.0 C runtime, so it should work on
other versions of Grand Prix World that were built with the same library. The hash only tells you whether your
copy is the one the results below were measured on. In another version, function addresses and the number of
named functions can differ.

## Set-up and analysis

Do these in order, **before** you analyse `gpw.exe`. Menu names can differ slightly between Ghidra versions;
look for the nearest match.

### 1. Import gpw.exe without analysing it

File > Import File, choose `gpw.exe`. Ghidra should detect *Portable Executable (PE)* and language
`x86:LE:32:default` (compiler `windows`). When Ghidra offers to analyse, answer **No**. You will start the
analysis yourself in step 5, after configuring it in steps 2 to 4.

### 2. Attach the database

Tools > Function ID > attach an existing FidDb, and select `fidb/libc_vc20_x86.fidb`. Keep the file somewhere
that will not move: Ghidra remembers its path.

The file holds two libraries, `libc_vc20:2.0:gcc` and `libc_vc20:2.0:windows`. Both are used; you do not
choose between them.

### 3. Make it the only active database

Tools > Function ID > choose the active databases, and **untick every database except
`libc_vc20_x86.fidb`.**

Why: Ghidra's installed FID databases cover much later Visual Studio libraries. They do not contain this old
runtime. In a first analysis of `gpw.exe` with them active, a handful of doubtful labels appeared on very
short functions (names such as `CSize::CSize` and a few `FID_conflict:` labels) that are not credible for this
program. With only this database active, every name that Function ID applies comes from the Visual C++ 2.0
library.

### 4. Lower the match threshold to 2.0

Analysis > Auto Analyze. In the list of analyzers, tick **Function ID**, select it, and in the options
panel set:

| Option | Set to | Default |
|---|---|---|
| **Instruction Count Threshold** | **2.0** | 14.6 |
| Multiple Match Threshold | leave at 30.0 | 30.0 |
| Always Apply FID Labels | leave off | off |

The threshold is the minimum match score for FID to apply a name. The score is roughly the number of
instructions in the function. At the default 14.6, many short functions (3 to 12 instructions) cannot reach it
even when the database holds them exactly. At 2.0 they can. Together with the second pass in step 5, this
raises the known library functions named in `gpw.exe` from 227 (default threshold, one pass) to 238 of 240,
with none wrong (the 240 is explained under "What you should see").

Leave the other analyzers at their defaults. This is a per-program setting, so set it each time you analyse a
fresh copy of `gpw.exe`.

### 5. Analyse, then analyse a second time

1. Click **Analyze** and let it finish.
2. Open Analysis > Auto Analyze again and click **Analyze** once more (no changes needed).
3. Save the program.

The second pass matters. Some functions are only matched after their neighbours have been named in the first
pass; on `gpw.exe` the second pass names six more functions (254 become 260). A third pass adds nothing.

## What you should see

With this procedure on the tested `gpw.exe` (version 1.01b):

- About **260 functions are named**, all inside the address range `0x0067C000` to `0x0068B000`, which is
  where the linker placed the C runtime.
- Of the 240 addresses known to hold a library function (found by an exact hash match between the library's
  code and `gpw.exe`; see [README_TECHNICAL_GPW.md](README_TECHNICAL_GPW.md), section 5.1), **238 are named
  correctly and none wrongly**.
- The other roughly 2,775 functions are mostly the game's own code. FID has nothing to say about them and they
  stay `FUN_xxxxxxxx`. The ones in the C runtime that stay unnamed are listed below.

To confirm the steps worked, check a few functions. In version 1.01b these addresses should carry the names
below (use Go To, key `G`). In another version the addresses may differ, so search the function list for the
name instead.

**Named as soon as the database is active.** These are also named at the default settings, so they confirm the
database is attached and active:

| Address | Name |
|---|---|
| `0x0068002F` | `__output` (the printf engine) |
| `0x0067D295` | `_fread` |
| `0x0067E265` | `_qsort` |

**Named only with steps 4 and 5.** At the default settings these stay `FUN_xxxxxxxx`, so they confirm the
threshold and the second pass were applied:

| Address | Name |
|---|---|
| `0x0067D88E` | `_rand` |
| `0x00682CE6` | `__heap_init` |
| `0x0067FB42` | `__cfltcvt` |
| `0x00687D2A` | `ctrlevent_capture` (not even a function until the second pass) |

If these four are still `FUN_xxxxxxxx`, check the threshold (step 4) and analyse a second time (step 5).

### Reading the names

- Ghidra cleans the names FID applies. A helper that is local to the library, such as `_write_char`, appears as
  `write_char`, `_ctrlevent_capture@4` as `ctrlevent_capture`, and the C++ name `?FindHandler@@YAX...` as
  `FindHandler`. Public functions such as `_fread`, and names that begin with two underscores, such as
  `__output`, keep their underscores.
- **`FID_conflict:<name>`** means several library functions match equally well and FID cannot tell which is
  right. The true name is normally one of them. Look at the callers. The usual cases are identical-code
  twins such as `_memcpy`/`_memmove`.
- Some twins stay as `FUN_`: `_fopen`/`__wfopen`, `_abs`/`_labs` and `__unlink`/`__wunlink` have identical
  code, so no hash can separate them.

### Functions that stay unnamed in the C runtime region

Of the 283 functions in the runtime region, 23 remain `FUN_`:

- 15 are 3 to 10 bytes long, too short for any FID to hash (stubs such as `__errno`).
- 3 are the twin pairs above.
- 2 are library helpers that the library itself leaves without a name.
- 1 is `?__CxxUnhandledExceptionFilter`.
- 2 have no match in the database.

Details are in [README_TECHNICAL_GPW.md](README_TECHNICAL_GPW.md).

## If no names appear

- Check Tools > Function ID: is `libc_vc20_x86.fidb` listed **and active**? If you replaced or deleted the file
  after attaching it, Ghidra no longer uses it and the analysis names nothing from the database: attach it
  again.
- Check the Function ID analyzer is ticked in Analysis > Auto Analyze, and its threshold really reads 2.0.
- You analysed with the default 14.6, or only once: about a dozen of the 240 known functions will be missing
  (227 are named), and the rest should still be named.
- Your `gpw.exe` is a different version from the tested one. Addresses and counts will differ, and a few
  functions may be named differently or not at all.
- If the analysis finished with no names at all, check that the database was attached and active when you
  analysed. Attach it, then use Analyze again (the second pass will pick the functions up).

## Using it from the command line

For Ghidra's headless mode, the threshold is the analysis option `Function ID.Instruction Count Threshold`.
Set it in a pre-script before analysis starts, for example a script containing

```java
setAnalysisOption(currentProgram, "Function ID.Instruction Count Threshold", "2.0");
```

and call `analyzeAll(currentProgram)` once more in a post-script for the second pass. Headless runs use the
databases that are active in your Ghidra user settings, so set the active database in the GUI first.

## What this is not

It does not decompile or rename the game's own functions, and it does not identify other libraries or
technologies in the program (for example the Windows and DirectX interfaces). It is a database for the C
runtime that was linked into `gpw.exe`. See [README_TECHNICAL_GPW.md](README_TECHNICAL_GPW.md) for how it was
built, the evidence behind it, and its limits.

## Licence and provenance

The database holds function hashes and names derived from Microsoft's Visual C++ 2.0 `LIBC.LIB`. It holds no
program code from that library. `gpw.exe` is a separate copyrighted game and is not part of this repository.
This repository has no licence. Without one, all rights stay with the author: GitHub's terms let others view
and fork a public repository, but nothing here grants permission to reuse or redistribute it.

This project is not affiliated with, endorsed by or connected to Microsoft or the owners of Grand Prix World.
Product names are used only to identify what the database applies to.
