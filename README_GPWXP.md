# Using the gpwxp.exe database

> *This document was written, and the database it describes was generated, with the assistance of artificial
> intelligence. There may be mistakes, but the database was tested enough to give a trustworthy result (see
> [README_TECHNICAL_GPWXP.md](README_TECHNICAL_GPWXP.md), section 5), apart from the ten names in the game's
> own code that this document lists as not being library functions.*

A Ghidra **Function ID (FID) database** that names the C runtime functions inside **Grand Prix World**'s
`gpwxp.exe`. Load it, set one analyzer option, analyse twice, and about 400 functions of the program's C
runtime get real names (`__output`, `_fread`, `_qsort`, `_malloc`, `__CrtDbgReport`, ...) in place of
`FUN_xxxxxxxx`.

This page explains how to use the database. The overview is in [README.md](README.md). For how the database
was made, what it contains and its limits, see [README_TECHNICAL_GPWXP.md](README_TECHNICAL_GPWXP.md).

## In short

1. Import `gpwxp.exe` into Ghidra, but do not analyse it yet.
2. Attach `fidb/libc_libcd_vc50sp3_x86.fidb` (Tools > Function ID).
3. Make it the only active database.
4. In Analysis > Auto Analyze, set the Function ID option **Instruction Count Threshold** to **6.0**.
5. Analyse, then analyse a second time, and save.

The sections below explain each step and what you should see.

## What you need

| | |
|---|---|
| Ghidra | 12.1.4 (tested). Other versions are untested. |
| The database | `fidb/libc_libcd_vc50sp3_x86.fidb` (in this repository), SHA-256 `0E0547D88F1EAACD6F94A83ADBE38693213905A66AE1EBF96CF880CF0F9B097E` |
| The program | Your own copy of Grand Prix World's `gpwxp.exe`, the Windows XP rebuild of version 1.00. It is **not** included here. |

The database was tested on this copy of the game:

```
SHA-256  FD0619879DFC43CA39AFACB775DCAD6336DD5F46AE1E58C942F2443AC654DE8C
```

(In PowerShell: `Get-FileHash gpwxp.exe -Algorithm SHA256`.)

You do not need this exact file. The database recognises the Visual C++ 5.0 (Service Pack 3) C runtime, so it
should work on other builds of Grand Prix World that were linked with the same libraries. The hash only tells
you whether your copy is the one the results below were measured on. In another build, function addresses and
the number of named functions can differ.

The name of the database file says what is inside: it holds both of the Visual C++ 5.0 libraries that
`gpwxp.exe` is linked with, `LIBC.LIB` (the release runtime) and `LIBCD.LIB` (the debug runtime).

## Set-up and analysis

Do these in order, **before** you analyse `gpwxp.exe`. Menu names can differ slightly between Ghidra versions;
look for the nearest match.

### 1. Import gpwxp.exe without analysing it

File > Import File, choose `gpwxp.exe`. Ghidra should detect *Portable Executable (PE)* and language
`x86:LE:32:default` (compiler `windows`). When Ghidra offers to analyse, answer **No**. You will start the
analysis yourself in step 5, after configuring it in steps 2 to 4.

### 2. Attach the database

Tools > Function ID > attach an existing FidDb, and select `fidb/libc_libcd_vc50sp3_x86.fidb`. Keep the file
somewhere that will not move: Ghidra remembers its path.

The file holds four libraries: `libcd_vc50sp3:5.0sp3:windows`, `libcd_vc50sp3:5.0sp3:gcc`,
`libc_vc50sp3:5.0sp3:windows` and `libc_vc50sp3:5.0sp3:gcc`. All are used; you do not choose between them.

### 3. Make it the only active database

Tools > Function ID > choose the active databases, and **untick every database except
`libc_libcd_vc50sp3_x86.fidb`.**

Why: Ghidra's installed FID databases, and any others you have attached, were not made from these libraries.
With only this database active, every name that Function ID applies comes from the Visual C++ 5.0 libraries.

### 4. Raise the match threshold to 6.0

Analysis > Auto Analyze. In the list of analyzers, tick **Function ID**, select it, and in the options
panel set:

| Option | Set to | Default |
|---|---|---|
| **Instruction Count Threshold** | **6.0** | 14.6 |
| Multiple Match Threshold | leave at 30.0 | 30.0 |
| Always Apply FID Labels | leave off | off |

The threshold is the minimum match score for FID to apply a name. The score is roughly the number of
instructions in the function. At the default 14.6, many short library functions cannot reach it. At 6.0 almost
every function that a threshold of 2.0 names is still named, while very short functions in the game's own code
that merely look like library functions mostly drop out. In the hash audit (see
[README_TECHNICAL_GPWXP.md](README_TECHNICAL_GPWXP.md), section 5.3), 6.0 names 358 of the 374 addresses that
match a library function exactly, against 339 at the default setting and 359 at 2.0.

A threshold of 2.0 gives 31 library names on functions in the game's own code, 21 of them
`__CrtDefaultAllocHook` on 10-byte functions, and a threshold of 6.0 leaves 10. The two real library functions
that 6.0 loses are tiny (`__NLG_Notify1` and the real `__CrtDefaultAllocHook`, 9 and 10 bytes).

Leave the other analyzers at their defaults. This is a per-program setting, so set it each time you analyse a
fresh copy of `gpwxp.exe`.

### 5. Analyse, then analyse a second time

1. Click **Analyze** and let it finish.
2. Open Analysis > Auto Analyze again and click **Analyze** once more (no changes needed).
3. Save the program.

The second pass matters. Some functions are only matched after their neighbours have been named in the first
pass; on `gpwxp.exe` the second pass names three more functions (419 become 422).

## What you should see

With this procedure on the tested `gpwxp.exe`:

- **422 functions are named.** About 400 of them are in the address range `0x00624520` to `0x0063E1F0`, where
  the linker placed the C runtime. That includes the C runtime's debug heap and report code
  (`__malloc_dbg`, `__free_dbg`, `__CrtCheckMemory`, `__CrtDbgReport`, ...).
- Of the 358 addresses in that range known to hold a library function (found by an exact hash match between the
  libraries' code and `gpwxp.exe`; see [README_TECHNICAL_GPWXP.md](README_TECHNICAL_GPWXP.md), section 5.2),
  **354 are named correctly and none wrongly**. The other 4 stay unnamed: a 28-byte group, the 47-byte
  `__alloca_probe` routine, the `_labs`/`_abs` twins and the 20-byte maths stubs.
- 10 more names, `Unwind@00642FA0` and its neighbours from `0x00642FA0`, are Ghidra's own names for C++
  exception clean-up code. They appear without any database.
- 10 names are on functions in the game's own code. They are not library functions (see below).
- The other roughly 2,750 functions are mostly the game's own code and stay `FUN_xxxxxxxx`. The ones in the C
  runtime that stay unnamed are listed below.

To confirm the steps worked, check a few functions. In the tested copy these addresses should carry the names
below (use Go To, key `G`). In another build the addresses may differ, so search the function list for the
name instead.

**Named as soon as the database is active.** These are also named at the default settings, so they confirm the
database is attached and active:

| Address | Name |
|---|---|
| `0x0062C1F0` | `__output` (the printf engine) |
| `0x0062A8B0` | `_fread` |
| `0x00626990` | `_qsort` |
| `0x006272F0` | `_malloc` |
| `0x0062A0E0` | `_strcmp` |
| `0x0062A020` | `_strchr` |
| `0x0062D1A0` | `__CrtDbgReport` (the debug runtime's report function) |
| `0x0062E520` | `__heap_init` |

**Named only with step 4.** At the default settings these stay `FUN_xxxxxxxx`, so they confirm the threshold
was applied:

| Address | Name |
|---|---|
| `0x00629200` | `_rand` |
| `0x00633580` | `__toupper` |
| `0x00635F10` | `__getmbcp` |
| `0x006376E0` | `__tolower` |

If the first eight are still `FUN_xxxxxxxx`, check that the database is attached and active (steps 2 and 3).
If only these four are, check the threshold (step 4) and that you analysed a second time (step 5).

### Reading the names

- Ghidra cleans the names FID applies. A helper that is local to the library, such as `_write_char`, appears as
  `write_char`, and a stdcall name such as `_ctrlevent_capture@4` as `ctrlevent_capture`. Public functions such
  as `_fread`, and names that begin with two underscores, such as `__output`, keep their underscores.
- **`FID_conflict:<name>`** means several library functions match equally well and FID cannot tell which is
  right. The true name is normally one of them. Look at the callers. On `gpwxp.exe` the two 664-byte functions
  at `0x00626C90` and `0x006382E0` are `FID_conflict:_memcpy`: they are `_memcpy` and `_memmove`, which have
  identical code.
- Some library functions carry plain names such as `realloc_help`, `shortsort` or `swap`. These are the names
  the library itself gives those routines.
- Some C++ names are shown in readable form, such as `~bad_typeid` and `` `scalar_deleting_destructor' ``, and
  others in a shortened form, such as `Block` for a constructor.

### The ten names in the game's own code

At threshold 6.0 ten names sit outside the runtime region, on very short functions (17 to 46 bytes). Each is a
game function whose code has the same shape as a library function. They are not library functions: each calls
or reads something different in the game. Ignore the names, or rename the functions.

| Address | Name given | What the function is |
|---|---|---|
| `0x00499550`, `0x00500780`, `0x005045D0`, `0x005046A0`, `0x00504710` | `scalar_deleting_destructor'` | the compiler-generated deleting destructor of a game class (the name describes it correctly, but the class is not a library class) |
| `0x00504750` | `~bad_typeid` | a destructor of a game class that calls its base-class destructor |
| `0x004BB480` | `___inc_tmpoff` | increments and returns a counter in the game's data |
| `0x004EDE60` | `raw_name` | returns the address of a field at offset `0x20` of its object |
| `0x005037F3` | `Block` | the constructor of a game class that sets its first field to zero |
| `0x0050754E` | `__mkgmtime` | a small wrapper that calls another game function; nothing calls it. The real `__mkgmtime` is at `0x006389D0` |

For nine of the ten, Ghidra also shows a jump stub near the start of the code (for example `0x00402C7F` for
`0x00499550`), carrying the same name. This is how the program was linked.

### Functions that stay unnamed in the C runtime region

Of the 441 functions in the runtime region (`0x00626000` to `0x00640000`, a rounder range than the named span
above), 40 remain `FUN_`:

- 18 are 5 to 33 bytes long, too short to reach the threshold.
- 18 are the pieces of six maths-function routines, each a 20-byte stub, a 9-byte piece and a body of 125 to
  187 bytes. For five of the six, the library holds the same code but leaves the body without a name, and the
  20-byte stubs are shared by nine functions, so FID cannot name them. The sixth matches nothing in the
  library.
- 4 are larger functions and helpers (561, 304, 67 and 47 bytes) that have no name or no match in the
  database.

Details are in [README_TECHNICAL_GPWXP.md](README_TECHNICAL_GPWXP.md).

## If no names appear

- Check Tools > Function ID: is `libc_libcd_vc50sp3_x86.fidb` listed **and active**? If you replaced or deleted
  the file after attaching it, Ghidra no longer uses it and the analysis names nothing from the database:
  attach it again.
- Check the Function ID analyzer is ticked in Analysis > Auto Analyze, and its threshold really reads 6.0.
- You analysed with the default 14.6, or only once: 339 of the 374 known functions are named correctly, against
  358 at 6.0 with two passes, so about 19 names are missing. The rest should still be named.
- Your `gpwxp.exe` is a different build from the tested one. Addresses and counts will differ, and a few
  functions may be named differently or not at all.
- If the analysis finished with no names at all, check that the database was attached and active when you
  analysed. Attach it, then use Analyze again (the second pass will pick the functions up).

## Using it from the command line

For Ghidra's headless mode, the threshold is the analysis option `Function ID.Instruction Count Threshold`.
Set it in a pre-script before analysis starts, for example a script containing

```java
setAnalysisOption(currentProgram, "Function ID.Instruction Count Threshold", "6.0");
```

and call `analyzeAll(currentProgram)` once more in a post-script for the second pass. Headless runs use the
databases that are active in your Ghidra user settings, so set the active database in the GUI first.

## What this is not

It does not decompile or rename the game's own functions, and it does not identify other libraries or
technologies in the program (for example the Windows and DirectX interfaces). It is a database for the C
runtime that was linked into `gpwxp.exe`. See [README_TECHNICAL_GPWXP.md](README_TECHNICAL_GPWXP.md) for how
it was built, the evidence behind it, and its limits.

## Licence and provenance

The database holds function hashes and names derived from Microsoft's Visual C++ 5.0 (Service Pack 3)
`LIBC.LIB` and `LIBCD.LIB`. It holds no program code from those libraries. `gpwxp.exe` is a separate
copyrighted game and is not part of this repository. This repository has no licence. Without one, all rights
stay with the author: GitHub's terms let others view and fork a public repository, but nothing here grants
permission to reuse or redistribute it.

This project is not affiliated with, endorsed by or connected to Microsoft or the owners of Grand Prix World.
Product names are used only to identify what the database applies to.
