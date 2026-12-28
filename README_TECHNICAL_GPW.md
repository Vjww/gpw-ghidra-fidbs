# How the gpw.exe FID database was made

> *This document was written, and the database it describes was generated, with the assistance of artificial
> intelligence. There may be mistakes, but the testing in section 5 was enough to give a trustworthy result.*

This document explains what `fidb/libc_vc20_x86.fidb` contains, how it was generated, what had to be fixed
along the way, what it was tested against, and how far the claim "this targets Grand Prix World" goes. For
using the database, see [README_GPW.md](README_GPW.md). The overview is in [README.md](README.md).

**In short:** the database was generated from the Visual C++ 2.0 C runtime library, after correcting a header
problem that made Ghidra disassemble many of the library's objects wrongly. On `gpw.exe` it names about 260
library functions, and 238 of the 240 known library functions correctly, none wrongly. It matches library code
only, so it should help with any program linked with the same library; it was tested on `gpw.exe` version 1.01b.

Contents:
[1. What the database targets](#1-what-the-database-targets) ·
[2. What it contains](#2-what-the-database-contains) ·
[3. The source library](#3-the-source-library) ·
[4. How it was generated](#4-how-it-was-generated) ·
[5. Testing on gpw.exe](#5-testing-on-gpwexe) ·
[6. What this work showed about Function ID](#6-what-this-work-showed-about-function-id) ·
[7. Limits and open items](#7-limits-and-open-items)

## 1. What the database targets

It is a Ghidra **Function ID** database built from the **C runtime library of Microsoft Visual C++ 2.0**: the
static, single-threaded `LIBC.LIB`, which also holds the C++ iostream classes. Ghidra can then recognise
those library functions inside a program that was linked with that library.

The program it was built for and tested on is Grand Prix World's `gpw.exe`, official version 1.01b
(SHA-256 `A3E39BE16790AAF525FA25478E62CE3411534C9649C9EE406606F16587BD3E8F`).

### How far "targets Grand Prix World" is true

The database is keyed to the **library**, not to the game. It names code that came from Visual C++ 2.0's
`LIBC.LIB`. That code is in `gpw.exe`, so it works there. Programs statically linked with the same library
benefit in the same way, including other versions of Grand Prix World built with it; only `gpw.exe` version
1.01b was tested.

What shows that `gpw.exe` was linked with this library and linker:

| Finding | How it was shown |
|---|---|
| The C runtime in `gpw.exe` is this library's code | 286 library functions have identical Function ID hashes (full and specific) in `gpw.exe`, including `__output` (572 instructions), `___strgtold12` (459), `__sopen`, `_fread`, `_qsort`, `_localtime`, `__heap_addblock` |
| It is the **2.0** library, not 2.1, 2.2 or 4.0 | Versions 2.1 and 2.2 have the same code as each other and differ from 2.0 in 31 members; for seven of those (`aw_cmp`, `aw_map`, `aw_str`, `heapinit`, `stricmp`, `tolower`, `toupper`) every hashable function in `gpw.exe` has the 2.0 full hash. Version 4.0 differs from 2.0 in 504 of 591 shared members and has a different heap |
| The linker was Visual C++ 2.0's | The PE header's linker version is 2.50 and the build date is 28 July 2000. The version matches the Visual C++ 2.0 linker banner (2.1 and 2.2 are 2.55, 4.0 is 3.00) |
| The DirectX interface-ID table is the DirectX 6.1 SDK's `dxguid.lib` | All 391 GUIDs of that library are in `gpw.exe` as one contiguous block of exactly 6,256 bytes (391 x 16) at `0x015ED8D8` |

The database matches library code, regardless of what compiled the rest of the program.

The 1,912 readable strings in the program's data sections hold no copyright or version banner from any other
library, and every source path is under `C:\gpw\` (74 strings, all of them `.cpp` files). The only string that
names a Microsoft product is the Windows registry key `SOFTWARE\Microsoft\Windows\CurrentVersion\Run`.

## 2. What the database contains

One file, two libraries, language `x86:LE:32:default`:

| | |
|---|---|
| File | `fidb/libc_vc20_x86.fidb` |
| SHA-256 | `DA88D08F25BD93D768BFA35FB325E7F0F0128A329D2D65A9E1BF42744A5DC6F1` |

| Library | Built from | Visited | Added | Left out |
|---|---|---|---|---|
| `libc_vc20:2.0:gcc` | 604 of the 607 objects | 1,236 | 1,130 | 106 (78 too short, 14 duplicates, 7 no symbol, 7 thunks) |
| `libc_vc20:2.0:windows` | the 3 objects with a `.drectve` section (`crt0init`, `wincrt0`, `wwincrt0`) | 5 | 4 | 1 (1 duplicate) |

That is 1,241 functions visited and 1,134 added.

There are two libraries because Ghidra requires every program in one library to have the same compiler spec.
The standard COFF loader gives the objects the spec `gcc`; the Microsoft COFF loader gave the three startup
objects `windows`. At analysis time the search is by processor language only, so both libraries are used on a
`windows` program such as `gpw.exe`.

The functions are the C runtime: stdio, string and character handling, locale and multibyte support, memory
and heap (`malloc`, the `_heap_*` routines), the 8087 floating-point support, structured and C++ exception
handling support (`___CxxFrameHandler`, `frame.obj`), the startup code, and the iostream classes.

"Too short" means below the minimum length Function ID can hash (`FAILS_MINIMUM_SHORTHASH_LENGTH`): very
short functions of a few instructions each (the 87-series stubs, `_getpid`, `__errno` and similar). No FID
database can hold them. A duplicate is a function with the same name and hash as one already in the library,
and "no symbol" means a local helper the library leaves unnamed.

## 3. The source library

`LIBC.LIB` from the `msvc20` folder of the official Visual C++ 2.0 distribution CD.

| | |
|---|---|
| Size | 734,716 bytes |
| SHA-256 | `5B327450B4A5D9E3859D953D3FEE1E35FDEA250AA5FA5E8F33C866148092C64C` |
| File date | 17 September 1994, 02:00 |
| Members | 610: 607 objects, two linker members and one long-names member |
| Built | the object members are dated 3 September 1994, 00:27:53 to 00:45:00 UTC; the linker members 02:54:07 UTC |

`LIBC.LIB` from the 2.1, 2.2 and 4.0 CDs was also compared (section 5.4).

## 4. How it was generated

### 4.1 Extraction

The 607 objects were extracted with Microsoft's `LIB.EXE` from the same CD (`LIB /list`, then
`LIB /extract:<name>` for each member).

### 4.2 The disassembly problem and its fix

Many of the objects disassembled wrongly in Ghidra (code at the wrong place, calls to address 0, jump tables
pointing nowhere). The cause is in the object headers. In these old-format COFF objects, the 4-byte field at
offset 8 of each 40-byte section header (the "physical address" field) holds the section's cumulative offset
(0, 18, 34, 2178, ...). Ghidra's COFF loader maps a section at that address when the field is non-zero, and at a
free address when it is zero. A non-zero value puts the section at a wrong address, so its symbols, relocations
and jump-table contents come out wrong by exactly that amount.

The fix is to set that field to 0 in every section header. It is done **in copies only**; no instruction is
changed and the originals are untouched.

| | |
|---|---|
| Objects | 607 |
| Section headers | 2,345; 1,742 had a non-zero field |
| Objects changed | 524 (83 identical: 77 already zero, 6 empty with no sections) |

Each change was verified byte for byte: the sizes are equal, the only bytes that differ are the non-zero bytes
of those fields in the original, and each is zero in the copy. The effect was checked in Ghidra on nine of the
hardest objects. The Microsoft COFF loader (used for the three `.drectve` objects) applies the same placement
rule, so the same fix was needed there. Whether the compiler spec (`gcc` or `windows`) changes the disassembly
was tested on two objects: it did not.

### 4.3 Importing and creating missing functions

All 607 fixed objects were imported into one Ghidra project and analysed with Ghidra's headless analyzer, using
the settings Ghidra's own Function ID tooling applies for building databases: Function ID, Library
Identification and the demanglers are switched off, Scalar Operand References is switched on, and switch
statements are fixed with the decompiler.

In some objects, a code section held several function symbols and no entry point, so auto-analysis never
started disassembling there (the first check of the imported objects flagged 70; functions were then created in
24 objects). Functions were created at labels that sit in code outside any function, by these rules:

- the name is the first label that starts with `__`, otherwise the first in sorted order; other labels stay as
  labels (for example `__fFSIN` with `fFSIN`),
- the code is disassembled from the label, and the function is created only if the code reaches an instruction
  with no fall-through (a `RET` or a `JMP`),
- a second step creates a function at every called-but-uncovered address (the first step had left called helper
  code disassembled but outside any function).

This created 98 functions in 24 objects, and 3 call-target helpers in `87trigh.obj`.

### 4.4 Validation of the imported objects

Each imported program was compared, read-only, with the symbols defined in its original object file. After the
repair, **586 of the 607 objects were clean** and 21 were flagged. The 21 fall into these groups:

- 12 contain exception filter and handler code reached only through data tables, which code-flow analysis
  cannot find (examined in detail in `hooks.obj`),
- 1 (`87trigh.obj`) has a single call instruction in a shared error tail that belongs to no function,
- 3 have tiny local helper functions with no symbol,
- 3 hold labels at unmapped addresses (data-only or empty objects),
- 2 hold data labels in a code section.

These were left as they are. One consequence: those functions' hashes leave out the handler code.

### 4.5 Populating the database

The database was built with Ghidra's Function ID functions in headless mode, with the project opened read-only.
There were three steps; once the file existed, each compiler spec got its own library:

1. An empty database file, `libc_vc20_x86.fidb`, was created.
2. The library `libc_vc20:2.0:gcc` was populated from every program in the project except `crt0init.obj`,
   `wincrt0.obj` and `wwincrt0.obj` (604 programs).
3. The library `libc_vc20:2.0:windows` was populated from those three programs.

The results are in section 2.

## 5. Testing on gpw.exe

### 5.1 Hash comparison

The Function ID hashes of every library function were compared with the hashes of the functions in `gpw.exe`
(3,035 functions, 3,018 of them hashable).

The library objects hold 1,219 functions, not counting 1,310 thunks (1,303 of one byte, which are stubs for
imported symbols, and seven of five bytes); 79 of the 1,219 are too short to hash, leaving 1,140.

Section 2 counts 1,241 functions visited when the database was populated, 22 more. Seven of the 22 are the
five-byte thunks: the population excluded seven functions as thunks. The other 15 equal the number of
duplicates it excluded (14 in the first library and 1 in the second), so the visited total is the number of
functions plus the number of duplicates. Populating each object separately, where duplicates between objects
cannot occur, visited 1,226 functions in total, which is the 1,219 functions and the seven thunks.

Of the 1,140 hashable library functions, 286 match on the full and the specific hash, 26 on the full hash only,
and 828 do not match. For each library function the comparison records the first address in the program with
the same hashes. Some of those addresses coincide (identical twins such as `_memcpy` and `_memmove`), so the 286
library functions point to **240 addresses** in the program. These are the addresses where the correct name is
known from the hash evidence (section 5.2 tests them).

16 of the 26 are not matches at all but look-alikes, mostly short stubs (for example `__execv` shares its full
hash with `_fopen`). The other ten are real: `__write`, `__strupr`, `_tolower`, `_toupper`, four `frame.obj`
functions and `terminate`/`_inconsistency` were all named by the database.

The full hash is not changed by linking. The specific hash also covers some address operands, which differ
between an object (stand-in addresses for external symbols) and a linked program, so it matches less often.
Checked byte for byte on `?terminate`: the instructions are identical and only addresses differ.

### 5.2 Naming test

Function ID was run on `gpw.exe` with only this database active, and the names were compared with the 240
addresses where an object function had matched on both hashes. Two settings were tried:

| Result | Default (threshold 14.6, one pass) | Threshold 2.0, two passes |
|---|---|---|
| Correct | 188 | 197 |
| Correct, in Ghidra's cleaned-up form of the name | 37 | 39 |
| `FID_conflict:` label containing the right name | 2 | 2 |
| Unnamed | 12 | 2 |
| No function at the address | 1 | 0 |
| Wrong | 0 | 0 |

With the recommended settings that is 238 of 240 (99.2%) named correctly, against 227 (94.6%) with the
defaults. The two left unnamed are twin pairs that no hash can separate (`_fopen`/`__wfopen` and
`_abs`/`_labs`). The one address with no function under the defaults is `_ctrlevent_capture@4` (`0x00687D2A`),
which is only created by the second pass.

### 5.3 False positives

Of the 3,035 functions, 22 carry a real name and are not among the 240 expected. 17 are consistent with a
library function of the same hash and name. `entry` is Ghidra's name for the entry point. Four more
(`__amsg_exit`, `_inconsistency`, `_abort`, `_raise`) are library functions whose body in the final dump differs
by a few bytes from the object's, so their hashes differ there, but their names are the library functions'
names. None is wrong.

With the threshold at 0, the matcher was asked about all 2,775 functions still unnamed: only 3 have any
candidate, and all 3 are twin pairs of library functions (`_fopen`/`__wfopen`, `_abs`/`_labs`,
`__unlink`/`__wunlink`). No game function coincidentally matches a library function's full hash.

One short stub (`_atoi` at `0x0067E5D5`) was verified by reading its code: it calls `_atol`, which matched
exactly.

This shows the database is safe **on `gpw.exe`**. It says nothing about other programs.

### 5.4 Library versions

The code sections of `LIBC.LIB` from the four CDs were compared member by member (read-only, members matched
by name):

| Comparison | Result |
|---|---|
| 2.1 against 2.2 | all 609 members have identical code |
| 2.0 against 2.1 and 2.2 | 576 of 607 identical, 31 differ, 2 added (`adj_fdiv.obj`, `testfdiv.obj`) |
| 2.0 against 4.0 | 87 identical, 504 differ, 16 only in 2.0, 66 only in 4.0 |

The heap code (`__heap_addblock`, `__heap_grow_region`, `__heap_new_region`) is in 2.0, 2.1 and 2.2 and not in
4.0, which uses `HeapCreate`/`HeapAlloc` and no `VirtualAlloc`. `gpw.exe` has the 2.0 versions.

## 6. What this work showed about Function ID

These are observations from this work, on Ghidra 12.1.4.

- The analyzer option for the match cutoff is `Function ID.Instruction Count Threshold`, default 14.6. The
  match score is roughly the number of hashed instructions plus a little for the specific hash, so short
  functions usually score 3 to 12 and are often left unnamed at the default. A short function that calls an
  already-matched function can score higher and be named (`_atoi`, 3 instructions, is). Lowering the threshold
  to 2.0, together with a second pass, takes the known functions named in `gpw.exe` from 227 to 238 of 240 with
  none wrong.
- A second analysis pass names more: at threshold 2.0 the named functions go from 254 to 260 (and one more
  function is found). A third and a fourth pass added nothing.
- Names are cleaned when applied: the single leading underscore is dropped from the names of functions that are
  local to the library (`_write_char` becomes `write_char`), while public C names such as `_fread` and names that
  begin with two underscores, such as `__output`, are kept. A stdcall suffix (`@4`) is dropped, C++ names are
  shortened, and `??2` and `??3` become `operator_new` and `operator_delete`.
- `FID_conflict:` means several candidates matched equally (usually identical-code twins such as `_memcpy`
  and `_memmove`).
- Ghidra's installed FID databases are for later libraries and added doubtful labels to this program, so they
  are best deactivated for it.
- A database file that is deleted and recreated has to be attached again before Ghidra uses it. Until then the
  analysis runs without it and does not say so.

## 7. Limits and open items

- **Short functions cannot be named.** 15 functions in the runtime region of `gpw.exe` (the address range
  `0x0067C000` to `0x0068B000`, where the linker placed the C runtime) are 3 to 10 bytes; the 78 functions in
  the library below the hash minimum are not in the database. They would need another method, such as naming
  by what they call.
- **Two functions in the runtime region have hashes but no candidate in the database:** `0x0067C3C0` (303 bytes)
  and `0x00685E1A` (29 bytes).
- **Exception-handler code reached only through data** is left out of the hashes of the functions it belongs to.
  The matches on `gpw.exe` were not affected.
- **Threshold 2.0 was chosen on `gpw.exe` only.** On another program, check the names it adds, as was done
  here.
- **One program, one copy.** Only the `gpw.exe` with the hash in section 1 was tested.
- **One library version.** Programs built with Visual C++ 2.1 or 2.2 share most of this library's code (576 of
  607 members are identical) and should mostly match. Version 4.0 differs in most members and will mostly not
  match. Later versions were not compared.
