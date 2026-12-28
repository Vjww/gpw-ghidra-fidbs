# How the gpwxp.exe FID database was made

> *This document was written, and the database it describes was generated, with the assistance of artificial
> intelligence. There may be mistakes, but the testing in section 5 was enough to give a trustworthy result,
> apart from the ten names in the game's own code that section 5.6 shows are not library functions.*

This document explains what `fidb/libc_libcd_vc50sp3_x86.fidb` contains, how it was generated, what had to be
fixed along the way, what it was tested against, and how far the claim "this targets Grand Prix World" goes.
For using the database, see [README_GPWXP.md](README_GPWXP.md). The overview is in [README.md](README.md).

**In short:** the database was generated from two libraries of Microsoft Visual C++ 5.0 Service Pack 3, the
release `LIBC.LIB` and the debug `LIBCD.LIB`, because `gpwxp.exe` contains code from both. Building it needed
a correction to the objects' section headers, a disassembly pass that the import does not do by itself, and a
step that rejoins hand-written routines that Ghidra had cut into pieces. At the recommended settings it names
422 functions in `gpwxp.exe`, about 400 of them in the C runtime. Of the 358 addresses in the C runtime region
where a library function matches the program exactly, 354 are named correctly (98.9%) and none wrongly. Ten
functions in the game's own code also carry library names; they are game functions with the same code shape,
not library functions (section 5.6).

Contents:
[1. What the database targets](#1-what-the-database-targets) ·
[2. What it contains](#2-what-the-database-contains) ·
[3. The source libraries](#3-the-source-libraries) ·
[4. How it was generated](#4-how-it-was-generated) ·
[5. Testing on gpwxp.exe](#5-testing-on-gpwxpexe) ·
[6. What this work showed about Function ID](#6-what-this-work-showed-about-function-id) ·
[7. Limits and open items](#7-limits-and-open-items)

## 1. What the database targets

It is a Ghidra **Function ID** database built from the **C runtime libraries of Microsoft Visual C++ 5.0
(Service Pack 3)**: the static, single-threaded release library `LIBC.LIB` and the static, single-threaded debug
library `LIBCD.LIB`. Ghidra can then recognise those library functions inside a program that was linked with
them.

The program it was built for and tested on is Grand Prix World's `gpwxp.exe`, a rebuild of version 1.00 made to
run on Windows XP (SHA-256 `FD0619879DFC43CA39AFACB775DCAD6336DD5F46AE1E58C942F2443AC654DE8C`, 2,739,712
bytes).

### How far "targets Grand Prix World" is true

The database is keyed to the **libraries**, not to the game. It names code that came from Visual C++ 5.0's
`LIBC.LIB` and `LIBCD.LIB`. That code is in `gpwxp.exe`, so it works there. Programs statically linked with the
same libraries benefit in the same way; only `gpwxp.exe` was tested.

What shows that `gpwxp.exe` was linked with these libraries and this linker:

| Finding | How it was shown |
|---|---|
| The C runtime in `gpwxp.exe` is these libraries' code | 516 library functions have identical Function ID hashes (full and specific) in `gpwxp.exe`, including `__output` (789 instructions), `__CrtDbgReport` (222), `__sopen` (325), `_qsort` (162), `_fread`, `_localtime` and `__heap_init` |
| The linker was Visual C++ 5.0's | The PE header's linker version is 5.10, and the build date is 24 June 2002 |
| Some of the tools were from Visual C++ 5.0 Service Pack 3 | The program's Rich header has a resource-converter entry, build 1668, which public Rich-header databases associate with the Visual Studio 97 SP3 `cvtres` 5.00.1668 (details below the table) |
| The debug runtime is linked | The debug heap and report code is in the program: the strings `Client hook allocation failure`, `_heapchk fails with…`, `Assertion failed!` and `_CrtDbgReport: String too long or IO Error` are in `LIBCD.LIB`'s `dbgheap.obj` and `dbgrpt.obj` and not in `LIBC.LIB`'s |
| The release runtime is linked as well | `_memcpy` and `_memmove` in the program are 664 bytes with the same Function ID hash as the release library's (`LIBCD.LIB`'s are 506 bytes), and `_strchr` is 193 bytes with the release library's hash |
| The DirectX interface-ID table is the DirectX 6.1 SDK's `dxguid.lib` | All 391 GUIDs of that library are in `gpwxp.exe` as one contiguous block of exactly 6,256 bytes (391 x 16) at `0x00645340` |

**The Rich header.** The program's Rich header contains a resource-converter entry, build 1668. Public
Rich-header databases and parsers, including Trail of Bits' pe-parse, RichPE and Vector35's view-pe, associate
this build with the Visual Studio 97 SP3 resource converter, `cvtres` version 5.00.1668. These are
community-maintained mappings rather than an official Microsoft specification; the version information of an
actual `cvtres.exe` was not independently verified. A second entry (product `0x0013`, build 8034, 7 objects) is
identified by BearParser as `Linker512` (Microsoft linker 5.12). This differs from the 5.10 linker version
recorded in the PE header. The precise provenance of build 8034 remains unresolved, so this entry is not used as
evidence for the service-pack attribution. The remaining 534 objects carry no tool information.

`gpwxp.exe` is a debug build: it links the debug runtime, its debug-information path is
`C:\Gpw\WinDebug\gpw.pdb`, and its game functions are reached through a table of jump stubs at the start of the
code, as incremental linking produces (section 5.6). Why the release library is linked as well is not known.

The database matches library code, regardless of what compiled the rest of the program.

The 2,008 readable strings in the program's data sections hold no copyright or version banner from any other
library, and every source path is under `C:\Gpw\` (74 strings, all of them `.cpp` files). The only strings that
name a Microsoft product are the C runtime's own message-box titles and assertion text (`Microsoft Visual C++
Debug Library`, `Microsoft Visual C++ Runtime Library`) and the Windows registry key
`SOFTWARE\Microsoft\Windows\CurrentVersion\Run`.

## 2. What the database contains

One file, four libraries, language `x86:LE:32:default`:

| | |
|---|---|
| File | `fidb/libc_libcd_vc50sp3_x86.fidb` |
| SHA-256 | `0E0547D88F1EAACD6F94A83ADBE38693213905A66AE1EBF96CF880CF0F9B097E` |

| Library | Built from | Visited | Added | Left out |
|---|---|---|---|---|
| `libcd_vc50sp3:5.0sp3:windows` | 506 `LIBCD.LIB` objects | 890 | 859 | 31 (24 duplicates, 7 too short) |
| `libcd_vc50sp3:5.0sp3:gcc` | 79 `LIBCD.LIB` objects | 429 | 379 | 50 (33 too short, 16 no symbol, 1 thunk) |
| `libc_vc50sp3:5.0sp3:windows` | 6 `LIBC.LIB` objects | 49 | 40 | 9 (6 too short, 3 duplicates) |
| `libc_vc50sp3:5.0sp3:gcc` | 579 `LIBC.LIB` objects | 1,159 | 1,058 | 101 (64 too short, 16 duplicates, 16 no symbol, 5 thunks) |

That is 2,527 functions visited and 2,336 added.

There are four libraries because Ghidra requires every program in one library to have the same compiler spec,
and the objects of each library split between the `windows` and `gcc` specs (506 and 79 for `LIBCD.LIB`, 6 and
579 for `LIBC.LIB`). At analysis time the search is by processor language only, so all four are used on a
`windows` program such as `gpwxp.exe`. The `libcd_` and `libc_` prefixes keep the debug and release code apart.

The functions are the C runtime: stdio, string and character handling, locale and multibyte support, memory
and heap including the debug heap (`__malloc_dbg`, `__free_dbg`, `__CrtCheckMemory`), the debug report
functions, the floating-point and maths support, structured and C++ exception handling support, and the startup
code.

"Too short" means below the minimum length Function ID can hash (`FAILS_MINIMUM_SHORTHASH_LENGTH`): very
short functions of a few instructions each. No FID database can hold them. A duplicate is a function with the
same name and hash as one already in the library, and "no symbol" means a local helper the library leaves
unnamed.

39 small objects, 118 to 143 bytes each and holding only symbol names such as `__mbschr` and `__tcschr`, could
not be imported from either library and are not in the database.

## 3. The source libraries

Both libraries are from a Visual C++ 5.0 Service Pack 3 installation.

| | `LIBC.LIB` | `LIBCD.LIB` |
|---|---|---|
| Size | 900,626 bytes | 2,382,322 bytes |
| SHA-256 | `3B5F43E920C37C8DA086B0D3EF0396E6517D44FCDCB4E7D03A6058620BC13EE3` | `BB958BF53FCC9669A4737366A85F7CEAE6A38F92FB4F87959A66AAB487964364` |
| Members | 627: 624 objects, two linker members and one long-names member | 627: 624 objects, two linker members and one long-names member |
| Built | the object members are dated 4 November 1997, 02:30:29 to 02:37:53 UTC | the object members are dated 4 November 1997, 02:31:37 to 02:54:03 UTC |

## 4. How it was generated

### 4.1 Extraction

The 624 objects of each library were extracted directly from the archive format, so no tool from the original
distribution was needed. No member name occurs twice in either library, so every object kept its own name.

### 4.2 The header problem and its fix

Some objects disassemble wrongly in Ghidra because of their headers. The 4-byte field at offset 8 of each
40-byte section header (the "physical address" field) should be zero in an object file. Where it is not, Ghidra's
COFF loader maps the section at that address, so the section's symbols, relocations and jump-table contents come
out wrong by exactly that amount. In these libraries the problem is not common:

| | `LIBCD.LIB` |
|---|---|
| Objects | 624 |
| Section headers | 4,319; 159 had a non-zero field, all in data sections (`.data`, `.rdata`, `.bss`) and none in code |
| Objects changed | 71 |

The fix is to set that field to 0 in a copy of each object. Only copies are changed, no instruction is touched,
and each copy is verified byte for byte against its original. 71 objects of `LIBC.LIB` were changed in the same
way. The small objects that the fix step could not parse (39 in `LIBCD.LIB`, 48 in `LIBC.LIB`) were copied
unchanged.

### 4.3 Importing, analysing and validating

The fixed objects were imported with Ghidra's headless analyzer, and analysed with Ghidra's default analyzers
and no FID database active. The default analyzers include the Microsoft demangler, so some C++ names in the
database are stored in demangled form (for example `~bad_typeid` and `` `scalar_deleting_destructor' ``); Ghidra's
own tooling for building databases would switch the demanglers off. Names do not affect the hashes, so the
matching is not affected. 585 of the 624 objects imported from each library; the 39 that did not are the
name-only objects of section 2.

A first check of the imported `LIBCD.LIB` objects flagged 563 of 585, and the cause was not the objects:
headless import with analysis switched off creates the functions from the symbols but does not disassemble
them, so there were no instructions to compare. After a full analysis pass and a repair step (creating
functions at labels that sit outside any function), **517 of the 585 objects were clean** and 68 flagged:

- about 38 hold labels at unmapped addresses (mostly the hand-written string and memory routines),
- 11 are maths routines with default-named functions,
- about 12 hold instructions outside any function (startup code and exception-handling support),
- 4 have code not covered by any function,
- `memcpy.obj` and `memmove.obj` have several of those problems at once,
- `87trigh.obj` has two.

Validation does not detect a routine that is cut into pieces, which is the problem in section 4.4.

### 4.4 Routines cut into pieces

This was the main difficulty. Many of the library's hand-written assembly routines have internal labels, and
Ghidra's analysis turns each label into a function of its own. Function ID hashes a whole function from its
entry point, so a database holding only the first piece of a routine can never match the whole routine in the
program. For example:

| Object | In the library | In `gpwxp.exe` |
|---|---|---|
| `strcmp.obj` | `_strcmp` (16 bytes), `dodwords` (57), `dopartial` (56) | one 129-byte function |
| `strncmp.obj` | `_strncmp` (26), `okay` (30) | one 56-byte function |
| `exsup.obj` | `__global_unwind2` (24), `_gu_return` (8) | one 32-byte function |

The sizes add up exactly. The fix is to rejoin the pieces in the imported objects before the database is built.
A piece is merged into the function before it when all of these hold:

- it is reached by a jump from, or by falling through from, exactly one other function, and that function
  starts at a lower address;
- no function other than that one (or the piece itself) calls it; calls from code that belongs to no function
  (padding that was decoded as code) are ignored; and
- if nothing jumps to it and the previous function merely runs into it, its label is a local label and not a
  public symbol.

Three rounds of this made 119 merges (100, then 14, then 5), covering `_strcmp`, `_strlen`, `_strcat`,
`_strncpy`, `_strstr`, `_memset`, `_memcmp`, `__allmul`, `__global_unwind2`, `__NLG_Notify` and others. The
`__adj_fdiv_r` routine alone was rejoined from 48 pieces. The `LIBC.LIB` objects needed no merging.

Two cases needed special handling:

- A piece that nothing jumps to (`okay` in `strncmp.obj`) is entered only by falling into it. Ghidra does not
  store a plain fall-through as a reference, so such a piece has to be found from the instruction before it.
- A piece such as `dodwords` is called from the end of `dopartial`, inside the same routine. A call from within
  the routine does not make the piece a separate function.

### 4.5 Populating the database

The database was built with Ghidra's Function ID functions in headless mode, with the projects opened
read-only. There were five steps:

1. An empty database file was created.
2. `libcd_vc50sp3:5.0sp3:windows` was populated from the `LIBCD.LIB` objects with the `windows` spec.
3. `libcd_vc50sp3:5.0sp3:gcc` was populated from those with the `gcc` spec.
4. `libc_vc50sp3:5.0sp3:windows` was populated from the `LIBC.LIB` objects with the `windows` spec.
5. `libc_vc50sp3:5.0sp3:gcc` was populated from those with the `gcc` spec.

The results are in section 2. Ghidra remembers an attached database by its path; when the file was deleted and
recreated at the same path, the old attachment was not usable and the database had to be attached again.

## 5. Testing on gpwxp.exe

### 5.1 How the result grew

Function ID was run on `gpwxp.exe` with only the database under test active, with two analysis passes. The
count of names, and of names in the game's own code (outside the C runtime region, which section 5.2
defines):

| Database | Threshold | Named | Names in game code |
|---|---|---|---|
| no database | any | 11 | none |
| `LIBCD.LIB` only, first build | 2.0 | 425 | 31 |
| `LIBCD.LIB` only, split routines rejoined | 2.0 | 438 | 31 |
| the same | 4.0 | 438 | 31 |
| the same | 6.0 | 415 | 10 |
| the same | 8.0 | 409 | 9 |
| `LIBCD.LIB` only, all merges | 6.0 | 420 | 10 |
| `LIBC.LIB` and `LIBCD.LIB` (this database) | 2.0 | 444 | 31 |
| **`LIBC.LIB` and `LIBCD.LIB` (this database)** | **6.0** | **422** | **10** |

The 11 names without a database are `entry` and ten `Unwind@` names that Ghidra gives to C++ clean-up code.
The second pass of the final run names three more functions (419 become 422).

A threshold of 4.0 changes nothing against 2.0. At 6.0 the names in game code fall from 31 to 10 and two real
library functions are lost (`__NLG_Notify1` and the real `__CrtDefaultAllocHook`, 9 and 10 bytes); 8.0 loses
more for almost no further gain. 6.0 is the recommended value.

### 5.2 Hash comparison

The Function ID hashes of every library function were compared with the hashes of the functions in `gpwxp.exe`
(3,170 functions, 3,156 of them hashable).

The library objects hold 2,478 functions, not counting 2,643 thunks (2,637 of one byte, which are stubs for
imported symbols, and six of five bytes); 112 of the 2,478 are too short to hash, leaving 2,366.

Section 2 counts 2,527 functions visited when the database was populated, 49 more. Six of the 49 are the
five-byte thunks: the population excluded six functions as thunks. The other 43 equal the number of duplicates
it excluded (24 in `libcd_vc50sp3:5.0sp3:windows`, 3 in `libc_vc50sp3:5.0sp3:windows` and 16 in
`libc_vc50sp3:5.0sp3:gcc`), so the visited total is the number of functions plus the number of duplicates.
Populating each object separately, where duplicates between objects cannot occur, visited 2,490 functions in
total (1,298 for `LIBCD.LIB` and 1,192 for `LIBC.LIB`). The 2,478 functions and six thunks make 2,484; the
other six are duplicates inside one object, `rtti.obj`, which holds three functions that repeat another in the
same object (two `` `scalar_deleting_destructor' `` and one `bad_cast`) in each library.

Of the 2,366 hashable library functions, 516 match on the full and the specific hash, 31 on the full hash only,
and 1,819 do not match. For each library function the comparison records the first address in the program
with the same hashes. Some of those addresses coincide (identical twins such as `_memcpy` and `_memmove`, and
identical functions that occur in both libraries), so the 516 library functions point to **374 addresses** in
the program. These are the addresses where the correct name is known from the hash evidence (section 5.3
tests them). 358 of them are in the C runtime region and 16 are in the game's own code. In this document "the C
runtime region" means `0x00626000` to `0x00640000`; it holds all 358. The functions that Function ID names run
from `0x00624520` (`__cfltcvt_init`) to `0x0063E1F0` (`__strcmpi`), a slightly wider span at its lower end.
Where the same hash occurs at further addresses, those addresses are covered by the check of the remaining
names in section 5.4.

### 5.3 Naming test

Function ID was run on `gpwxp.exe` with only this database active, and the names were compared with the 374
addresses, at three settings:

| Result | Default (14.6, one pass) | Threshold 2.0, two passes | Threshold 6.0, two passes |
|---|---|---|---|
| Correct | 318 | 334 | 333 |
| Correct, in Ghidra's cleaned-up form of the name | 17 | 21 | 21 |
| `FID_conflict:` label containing the right name | 4 | 4 | 4 |
| Unnamed | 35 | 15 | 16 |
| Wrong | 0 | 0 | 0 |

Counting the names in Ghidra's cleaned-up form as correct, the totals are 339 of 374 (90.6%) at the default
settings, 359 (96.0%) at 2.0 and **358 (95.7%) at 6.0**, and **no name is wrong at any setting**. Ghidra
shows a C++ constructor such as `??0Block@HeapManager@@QAE@XZ` as `Block`; that is one of the cleaned-up
names.

At 6.0, in the C runtime region 354 of the 358 addresses are named correctly. The four left unnamed are
`0x006270C0` (28 bytes, six candidate names), `0x00627260` (47 bytes, `$$$00001` or `__alloca_probe`),
`0x006272C0` (`_labs` and `_abs`, identical code) and `0x006294C0` (the 20-byte maths stub shared by nine
functions). In the game's own code, 4 of the 16 addresses are named (`Block`, one `scalar_deleting_destructor`,
`___inc_tmpoff` and `__mkgmtime`) and 12 stay unnamed: very short game functions that match library functions
exactly and fall below the threshold. At 2.0 one more of them is named. The four that are named are game
functions, not library functions (section 5.6).

### 5.4 False positives

Of the 422 names at 6.0, 358 are at the 374 expected addresses. The other 64 were checked against the
library: 44 have the same full hash and the same name as a library function (including `raw_name`, four more
`scalar_deleting_destructor` and `~bad_typeid` in the game's code), none has a different name from a library
function with the same hash, and 20 have no library function with the same full hash. Those 20 are `entry`,
the ten `Unwind@` names that Ghidra gives itself, and nine C runtime functions: `__amsg_exit`,
`fast_error_exit`, `_CrtMessageWindow`, `terminate`, `unexpected`, `_inconsistency`, `_raise`,
`__CxxUnhandledExceptionFilter` and `_abort`. Each of the nine carries the name of a C runtime function
that has a different hash.

### 5.5 Names in the game's own code

At 2.0, 21 of the 31 names in game code are `__CrtDefaultAllocHook` on 10-byte functions, many of them at
10-byte spacing, where the library has one copy; the real one is at `0x0062E1C0`. At 6.0 these are gone.

The ten that remain at 6.0 are on very short functions of 17 to 46 bytes: five `scalar_deleting_destructor`
(`0x00499550`, `0x00500780`, `0x005045D0`, `0x005046A0`, `0x00504710`), `___inc_tmpoff`, `raw_name`, `Block`,
`~bad_typeid` and `__mkgmtime`. Section 5.6 shows what they are.

### 5.6 What the ten names in game code are

The ten functions were read in Ghidra and compared with the library functions they matched. All ten are game
functions. Each has the same code shape as a library function, but calls or reads something different in the
game, and none is referenced from library code:

| Game function | Matched library function | How the game's copy differs |
|---|---|---|
| `0x00499550`, `0x00500780`, `0x005045D0`, `0x005046A0` (`` `scalar_deleting_destructor' ``) | the deleting destructors of the exception and type-information classes | the same code, but each calls the destructor of a different game class (`0x00496600`, `0x0050380A`, `0x00501F1D`, `0x0050282B`) |
| `0x00504710` (`` `scalar_deleting_destructor' ``) | the deleting destructor of `bad_typeid` | calls the game function at `0x00504750`, not the library's `~bad_typeid` |
| `0x00504750` (`~bad_typeid`) | `~bad_typeid`, which calls `~exception` | calls the game function `0x00501F1D` |
| `0x004BB480` (`___inc_tmpoff`) | `___inc_tmpoff`, which increments `__tmpoff` | increments a counter at `0x00D8BCF4` in the game's data |
| `0x004EDE60` (`raw_name`) | `type_info::raw_name`, which returns `this + 8` | returns `this + 0x20` (this is why only the full hash matches) |
| `0x005037F3` (`Block`) | the constructor of `HeapManager::Block` | identical instructions; a game class, whose destructor is the next function, `0x0050380A`, called from the deleting destructor at `0x00500780` |
| `0x0050754E` (`__mkgmtime`) | `__mkgmtime`, which calls `__make_time_t` | calls the game function `0x00507561` (310 bytes); nothing refers to it. The real `__mkgmtime` is at `0x006389D0` |

Nine of the ten are reached only through the table of jump stubs at the start of the code (for example
`0x00402C7F` jumps to `0x00499550`); Ghidra gives each stub the name of its target. That table is what
incremental linking produces, and it fits the debug build of section 1. The game functions shown here are
unoptimised, with the full frame set-up and tear-down, which is why short game functions can look exactly like
short library functions.

The names are therefore correct only in role (a deleting destructor is a deleting destructor), never in identity.
The database cannot separate them: their hashes equal the library functions' hashes, and a threshold high enough
to drop the 46-byte destructors (16 instructions each) would also drop real library functions, as the default
threshold of 14.6 does.

### 5.7 Checking the unnamed functions by hash

Before the release library was added, 11 unexplained functions in the runtime region were hashed (the six
three-piece routines merged into one function each, and five more) and looked up among the functions of both
libraries:

| In `gpwxp.exe` | Match in `LIBC.LIB` |
|---|---|
| `0x0062A020`, 193 bytes | `_strchr` |
| `0x00626C90` and `0x006382E0`, 664 bytes | `_memcpy` and `_memmove` (identical code) |
| five of the six three-piece routines (20 + 9 + 125 to 157 bytes) | the 20-byte stub is the same in nine maths functions, and the large piece is the unnamed body of `atan`, `tan`, `sqrt`, `cos` and `sin` |
| `0x0062A380` (20 + 9 + 187 bytes) | none |
| `0x00631D85`, 304 bytes | an unnamed helper in `87cdisp.obj` |
| `0x006263D0`, 561 bytes | none |

None of the 11 matched `LIBCD.LIB`. This is what showed that `gpwxp.exe` also contains release-library code, and
led to adding `LIBC.LIB` to the database.

## 6. What this work showed about Function ID

These are observations from this work, on Ghidra 12.1.4.

- Function ID hashes a function from its entry point to the end of the body Ghidra gave it. The functions in
  the database have to be cut the same way as the functions in the program, so compare the size of an
  unmatched function in the program with the sizes of the candidates in the library: when the sizes add up
  across pieces, the routine was cut up.
- A headless import with analysis switched off does not disassemble the code of a COFF object. Validation
  reports a very large number of problems until a full analysis pass has run.
- Ghidra does not store a plain fall-through as a reference. A piece of a routine that is entered only by
  falling into it has no references to it.
- Two libraries can hold different code for the same routine: `_memcpy` is 506 bytes in `LIBCD.LIB` and 664
  bytes in `LIBC.LIB`. A program that mixes the two needs both in the database.
- Identical-code twins give `FID_conflict:` names (`_memcpy` and `_memmove` here). The same code in a debug and
  a release library, held in one database, does not.
- The best threshold depends on the program. Here 2.0 gave 31 names in game code, and 6.0 was needed.
- A second analysis pass names more: at threshold 6.0 the named functions go from 419 to 422.
- Names are cleaned when applied: the single leading underscore is dropped from the names of functions that are
  local to the library (`_fdiv_main_routine` becomes `fdiv_main_routine`), while public C names such as `_fread`
  and names that begin with two underscores are kept. C++ names are shortened (`??0Block@HeapManager@@QAE@XZ`
  becomes `Block`).
- A database file that is deleted and recreated has to be attached again before Ghidra uses it. Until then the
  analysis runs without it and does not say so.

## 7. Limits and open items

- **The accuracy figures rest on hashes.** An expected name is one that a library function matched exactly on
  both hashes. In the C runtime region that is reliable. In the game's own code it is not: a hash match on a
  very short function does not show that it is the library function, and the four matches there are not.
- **Ten functions in the game's own code carry library names** at the recommended threshold. They are game
  functions with the same code shape as library functions (section 5.6). Nine of them match a library function
  exactly on both the full and the specific hash; `raw_name` matches on the full hash only. The database
  cannot tell them apart from the real functions.
- **40 functions in the runtime region stay unnamed:** 18 are 5 to 33 bytes long; 18 are the pieces of six
  maths routines (the library leaves their bodies without a name, the 20-byte stubs are shared by nine
  functions, and one routine matches nothing); 4 are larger helpers (561, 304, 67 and 47 bytes).
- **`_memcpy` and `_memmove` cannot be told apart** by hash. They are `FID_conflict:_memcpy` at both addresses.
- **The 39 name-only objects** of each library are not in the database.
- **The Rich-header entry for product `0x0013` is identified as Microsoft `Linker512` (version 5.12), but its
  build number, 8034, is not reliably associated with a specific release.** Why this record appears alongside
  the 5.10 linker version in the PE header is unexplained. The reason both the release and the debug library
  were linked is also unknown.
- **The attribution of some tools to Visual C++ 5.0 SP3** relies on community-maintained Rich-header mappings
  for resource-converter build 1668, together with the PE header's linker version 5.10. This evidence does not
  establish that every tool used in the build came from SP3.
- **Threshold 6.0 was chosen on `gpwxp.exe` only.** On another program, check the names it adds, as was done
  here.
- **One program, one copy.** Only the `gpwxp.exe` with the hash in section 1 was tested.
- **One library version, and no other versions tested.** The database was built from the Visual C++ 5.0 SP3
  libraries only. How closely programs built with other Visual C++ versions would match is unknown.
