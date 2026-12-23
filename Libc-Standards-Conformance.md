# Libc Standards Conformance

This page lists the functions that Serena's libc provides, the standard that each one comes from and its implementation status. Functions are grouped by the header in which they are declared. Function-like macros are listed too.

Libc implements the C99 standard library, plus selected functions from C11, C23 and POSIX. POSIX conformance is not a goal: POSIX functions are added where they make it easier to port existing software. The math headers (`<complex.h>`, `<fenv.h>`, `<float.h>`, `<math.h>` and `<tgmath.h>`) belong to libm and are covered in [Libm Standards Conformance](https://github.com/dplanitzer/Serena/wiki/Libm-Standards-Conformance). The `<serena/...>` headers declare the Serena specific system APIs and are not covered here.

**Standard** names the standard that introduced the function. C95 stands for Amendment 1 to C89. *Serena* marks functions that are not part of any standard. Functions marked with † are only declared if `_POSIX_SOURCE` is defined.

| Status | Meaning |
|---|---|
| ✅ Complete | Implemented and conforms to the listed standard. C library functions are judged against C99 or, if newer, the standard that introduced them |
| ⚠️ Partial | Implemented, but with a limitation that is described in the note |
| ❌ Missing | Part of the C standard, but not implemented |

Missing functions are only listed for the C standards and not for POSIX. The optional bounds-checking functions from C11 Annex K are not implemented, except for `strnlen_s`.

## Header Index

Standard C headers:
[`<assert.h>`](#asserth),
[`<ctype.h>`](#ctypeh),
[`<inttypes.h>`](#inttypesh),
[`<locale.h>`](#localeh),
[`<setjmp.h>`](#setjmph),
[`<signal.h>`](#signalh),
[`<stdalign.h>`](#stdalignh),
[`<stdarg.h>`](#stdargh),
[`<stdckdint.h>`](#stdckdinth),
[`<stddef.h>`](#stddefh),
[`<stdio.h>`](#stdioh),
[`<stdlib.h>`](#stdlibh),
[`<string.h>`](#stringh),
[`<time.h>`](#timeh),
[`<uchar.h>`](#ucharh),
[`<wchar.h>`](#wcharh),
[`<wctype.h>`](#wctypeh)

Extension headers:
[`<ext/atomic.h>`](#extatomich),
[`<ext/bit.h>`](#extbith),
[`<ext/byteswap.h>`](#extbyteswaph),
[`<ext/ckdint.h>`](#extckdinth),
[`<ext/endian.h>`](#extendianh),
[`<ext/hash.h>`](#exthashh),
[`<ext/inttypes.h>`](#extinttypesh),
[`<ext/math.h>`](#extmathh),
[`<ext/nanotime.h>`](#extnanotimeh),
[`<ext/queue.h>`](#extqueueh),
[`<ext/rc.h>`](#extrch),
[`<ext/stdio.h>`](#extstdioh),
[`<ext/stdlib.h>`](#extstdlibh),
[`<ext/string.h>`](#extstringh)

Other: [Headers without Functions](#headers-without-functions), [Missing Headers](#missing-headers)

## Standard C Headers

### `<assert.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `assert` | C89 | ✅ Complete | Macro. Defining `__ASSERT_LOD` as 0, 1 or 2 reduces the information that is printed |
| `static_assert` | C11 | ❌ Missing | Use `__STATIC_ASSERT` instead |
| `__STATIC_ASSERT` | Serena | ✅ Complete | Macro. Takes a unique identifier instead of a message as its second argument |

### `<ctype.h>`

The functions classify and convert ASCII characters only.

| Function | Standard | Status | Note |
|---|---|---|---|
| `isalnum` | C89 | ✅ Complete | |
| `isalpha` | C89 | ✅ Complete | |
| `islower` | C89 | ✅ Complete | |
| `isupper` | C89 | ✅ Complete | |
| `isdigit` | C89 | ✅ Complete | |
| `isxdigit` | C89 | ✅ Complete | |
| `iscntrl` | C89 | ✅ Complete | |
| `isgraph` | C89 | ✅ Complete | |
| `isspace` | C89 | ✅ Complete | |
| `isblank` | C99 | ✅ Complete | |
| `isprint` | C89 | ✅ Complete | |
| `ispunct` | C89 | ✅ Complete | |
| `tolower` | C89 | ✅ Complete | |
| `toupper` | C89 | ✅ Complete | |

### `<inttypes.h>`

Also defines the C99 `PRI` and `SCN` format macros. The C23 macros for binary output and input (e.g. `PRIb32`) are not defined.

| Function | Standard | Status | Note |
|---|---|---|---|
| `imaxabs` | C99 | ✅ Complete | |
| `imaxdiv` | C99 | ✅ Complete | |
| `strtoimax` | C99 | ✅ Complete | See `strtol` |
| `strtoumax` | C99 | ✅ Complete | See `strtol` |
| `wcstoimax` | C99 | ✅ Complete | See `strtol` |
| `wcstoumax` | C99 | ✅ Complete | See `strtol` |

### `<locale.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `setlocale` | C89 | ✅ Complete | `"C"` is the only locale. `""`, `"POSIX"`, `"C.UTF-8"` and `"C.utf8"` are other names for it |
| `localeconv` | C89 | ✅ Complete | |

### `<setjmp.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `setjmp` | C89 | ✅ Complete | |
| `longjmp` | C89 | ✅ Complete | |

### `<signal.h>`

C signals are implemented on top of Serena signals and CPU exceptions. See [Signals](https://github.com/dplanitzer/Serena/wiki/Signals) and [Exceptions](https://github.com/dplanitzer/Serena/wiki/Exceptions).

| Function | Standard | Status | Note |
|---|---|---|---|
| `signal` | C89 | ⚠️ Partial | A `SIGINT` or `SIGTERM` handler runs concurrently with the program on its own virtual processor instead of interrupting it. `SIG_IGN` is treated like `SIG_DFL` for CPU exceptions |
| `raise` | C89 | ✅ Complete | The default action of `SIGINT` and `SIGTERM` terminates the process asynchronously, so `raise` may return first |

### `<stdalign.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `alignof` | C11 | ✅ Complete | Macro |
| `alignas` | C11 | ❌ Missing | Needs compiler support, which vbcc does not have |

### `<stdarg.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `va_start` | C89 | ✅ Complete | Macro. The C23 form without a second argument is not supported |
| `va_arg` | C89 | ✅ Complete | Macro |
| `va_copy` | C99 | ✅ Complete | Macro |
| `va_end` | C89 | ✅ Complete | Macro |

### `<stdckdint.h>`

[`<ext/ckdint.h>`](#extckdinth) declares faster versions for operands and a result of the same type.

| Function | Standard | Status | Note |
|---|---|---|---|
| `ckd_add` | C23 | ✅ Complete | Macro. The result argument may be evaluated more than once |
| `ckd_sub` | C23 | ✅ Complete | See `ckd_add` |
| `ckd_mul` | C23 | ✅ Complete | See `ckd_add` |

### `<stddef.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `offsetof` | C89 | ✅ Complete | Macro |
| `unreachable` | C23 | ❌ Missing | |

### `<stdio.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `fopen` | C89 | ✅ Complete | Supports the C11 `x` mode |
| `freopen` | C89 | ✅ Complete | A `NULL` filename (mode change) fails with `ENOTSUP`. C99 leaves the permitted changes to the implementation |
| `fdopen` † | POSIX.1-1988 | ✅ Complete | |
| `fclose` | C89 | ✅ Complete | |
| `fileno` † | POSIX.1-1988 | ✅ Complete | |
| `setbuf` | C89 | ✅ Complete | |
| `setvbuf` | C89 | ✅ Complete | |
| `clearerr` | C89 | ✅ Complete | |
| `feof` | C89 | ✅ Complete | |
| `ferror` | C89 | ✅ Complete | |
| `ftell` | C89 | ✅ Complete | |
| `fseek` | C89 | ✅ Complete | |
| `ftello` † | POSIX.1-2001 | ✅ Complete | |
| `fseeko` † | POSIX.1-2001 | ✅ Complete | |
| `fgetpos` | C89 | ✅ Complete | |
| `fsetpos` | C89 | ✅ Complete | |
| `rewind` | C89 | ✅ Complete | |
| `getline` † | POSIX.1-2008 | ✅ Complete | |
| `getdelim` † | POSIX.1-2008 | ✅ Complete | |
| `fgetc` | C89 | ✅ Complete | |
| `getc` | C89 | ✅ Complete | |
| `fgets` | C89 | ✅ Complete | |
| `fputc` | C89 | ✅ Complete | |
| `putc` | C89 | ✅ Complete | |
| `fputs` | C89 | ✅ Complete | |
| `ungetc` | C89 | ✅ Complete | One character of push back is guaranteed |
| `fread` | C89 | ✅ Complete | |
| `fwrite` | C89 | ✅ Complete | |
| `fflush` | C89 | ✅ Complete | |
| `getchar` | C89 | ✅ Complete | |
| `gets` | C89 | ✅ Complete | Removed in C11. Can't be used safely, use `fgets` instead |
| `putchar` | C89 | ✅ Complete | |
| `puts` | C89 | ✅ Complete | |
| `printf` | C89 | ✅ Complete | Also supports the C23 `%b` and `%B` conversions. The C23 `%wN` length modifiers and the POSIX positional arguments (e.g. `%1$d`) are not supported |
| `vprintf` | C89 | ✅ Complete | See `printf` |
| `fprintf` | C89 | ✅ Complete | See `printf` |
| `vfprintf` | C89 | ✅ Complete | See `printf` |
| `sprintf` | C89 | ✅ Complete | See `printf` |
| `vsprintf` | C89 | ✅ Complete | See `printf` |
| `snprintf` | C99 | ✅ Complete | See `printf` |
| `vsnprintf` | C99 | ✅ Complete | See `printf` |
| `asprintf` † | POSIX.1-2024 | ✅ Complete | See `printf` |
| `vasprintf` † | POSIX.1-2024 | ✅ Complete | See `printf` |
| `scanf` | C89 | ✅ Complete | Also supports the C23 `%b` conversion. The C23 `%wN` length modifiers, the POSIX `%m` modifier and the POSIX positional arguments are not supported |
| `vscanf` | C99 | ✅ Complete | See `scanf` |
| `fscanf` | C89 | ✅ Complete | See `scanf` |
| `vfscanf` | C99 | ✅ Complete | See `scanf` |
| `sscanf` | C89 | ✅ Complete | See `scanf` |
| `vsscanf` | C99 | ✅ Complete | See `scanf` |
| `perror` | C89 | ✅ Complete | |
| `remove` | C89 | ✅ Complete | |
| `rename` | C89 | ✅ Complete | |
| `tmpnam` | C89 | ✅ Complete | Creates the name in the directory `TMPDIR` or, if not set, `/tmp` |
| `tmpfile` | C89 | ✅ Complete | See `tmpnam` |

### `<stdlib.h>`

The multibyte encoding is UTF-8 and a `wchar_t` holds a UTF-32 code point. Also declares the POSIX variable `environ` †.

| Function | Standard | Status | Note |
|---|---|---|---|
| `malloc` | C89 | ✅ Complete | |
| `calloc` | C89 | ✅ Complete | |
| `realloc` | C89 | ✅ Complete | |
| `free` | C89 | ✅ Complete | |
| `aligned_alloc` | C11 | ❌ Missing | |
| `free_sized` | C23 | ❌ Missing | |
| `free_aligned_sized` | C23 | ❌ Missing | |
| `memalignment` | C23 | ❌ Missing | |
| `_abort_on_nomem` | Serena | ✅ Complete | Makes the memory allocation functions terminate the process if they run out of memory |
| `abort` | C89 | ✅ Complete | |
| `atexit` | C89 | ✅ Complete | Up to 32 functions |
| `exit` | C89 | ✅ Complete | |
| `_Exit` | C99 | ✅ Complete | Does not flush streams |
| `at_quick_exit` | C11 | ❌ Missing | |
| `quick_exit` | C11 | ❌ Missing | |
| `call_once` | C23 | ❌ Missing | Declared in `<threads.h>` in C11 |
| `atof` | C89 | ✅ Complete | |
| `atoi` | C89 | ✅ Complete | |
| `atol` | C89 | ✅ Complete | |
| `atoll` | C99 | ✅ Complete | |
| `strtol` | C89 | ✅ Complete | Also accepts the C23 `0b` prefix if the base is 0 or 2 |
| `strtoll` | C99 | ✅ Complete | See `strtol` |
| `strtoul` | C89 | ✅ Complete | See `strtol` |
| `strtoull` | C99 | ✅ Complete | See `strtol` |
| `strtof` | C99 | ✅ Complete | |
| `strtod` | C89 | ✅ Complete | |
| `strtold` | C99 | ✅ Complete | `long double` has the same format as `double` |
| `strfromd` | C23 | ❌ Missing | |
| `strfromf` | C23 | ❌ Missing | |
| `strfroml` | C23 | ❌ Missing | |
| `srand` | C89 | ✅ Complete | |
| `rand` | C89 | ✅ Complete | |
| `rand_r` † | POSIX.1-1996 | ✅ Complete | Removed in POSIX.1-2024 |
| `getenv` | C89 | ✅ Complete | |
| `setenv` † | POSIX.1-2001 | ✅ Complete | |
| `unsetenv` † | POSIX.1-2001 | ✅ Complete | |
| `putenv` † | POSIX.1-2001 | ✅ Complete | Use is discouraged, use `setenv` instead |
| `system` | C89 | ✅ Complete | Runs the command with the Serena shell |
| `abs` | C89 | ✅ Complete | |
| `labs` | C89 | ✅ Complete | |
| `llabs` | C99 | ✅ Complete | |
| `div` | C89 | ✅ Complete | |
| `ldiv` | C89 | ✅ Complete | |
| `lldiv` | C99 | ✅ Complete | |
| `bsearch` | C89 | ✅ Complete | |
| `qsort` | C89 | ✅ Complete | Not stable |
| `mblen` | C89 | ✅ Complete | |
| `mbtowc` | C89 | ✅ Complete | |
| `wctomb` | C89 | ✅ Complete | |
| `mbstowcs` | C89 | ✅ Complete | |
| `wcstombs` | C89 | ✅ Complete | |

### `<string.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `strlen` | C89 | ✅ Complete | |
| `strnlen` † | POSIX.1-2008 | ✅ Complete | |
| `strnlen_s` | C11 Annex K | ✅ Complete | Only declared if `__STDC_WANT_LIB_EXT1__` is defined as 1 or `<ext/string.h>` is included |
| `strcpy` | C89 | ✅ Complete | |
| `strncpy` | C89 | ✅ Complete | |
| `strcat` | C89 | ✅ Complete | |
| `strncat` | C89 | ✅ Complete | |
| `strcmp` | C89 | ✅ Complete | |
| `strncmp` | C89 | ✅ Complete | |
| `strchr` | C89 | ✅ Complete | |
| `strrchr` | C89 | ✅ Complete | |
| `strstr` | C89 | ✅ Complete | |
| `strcoll` | C89 | ✅ Complete | Same as `strcmp` in the `"C"` locale |
| `strxfrm` | C89 | ✅ Complete | |
| `strspn` | C89 | ✅ Complete | |
| `strcspn` | C89 | ✅ Complete | |
| `strpbrk` | C89 | ✅ Complete | |
| `strtok` | C89 | ✅ Complete | Not safe for concurrent use |
| `strdup` | C23 | ✅ Complete | In POSIX since POSIX.1-2001 |
| `strndup` | C23 | ✅ Complete | In POSIX since POSIX.1-2008 |
| `strerror` | C89 | ✅ Complete | |
| `memchr` | C89 | ✅ Complete | |
| `memcmp` | C89 | ✅ Complete | |
| `memset` | C89 | ✅ Complete | |
| `memset_explicit` | C23 | ❌ Missing | |
| `memcpy` | C89 | ✅ Complete | |
| `memccpy` | C23 | ❌ Missing | |
| `memmove` | C89 | ✅ Complete | |

### `<time.h>`

Serena does not support real-time clocks and time zones yet. `time_t` is a signed 32-bit type.

| Function | Standard | Status | Note |
|---|---|---|---|
| `clock` | C89 | ⚠️ Partial | Returns the time since boot instead of the processor time used by the process |
| `time` | C89 | ⚠️ Partial | Returns the seconds since boot instead of the calendar time |
| `timespec_get` | C11 | ❌ Missing | Use `clock_time` from `<serena/clock.h>` instead |
| `timespec_getres` | C23 | ❌ Missing | |
| `mktime` | C89 | ⚠️ Partial | Local time is always UTC |
| `timegm` | C23 | ❌ Missing | |
| `localtime` | C89 | ⚠️ Partial | Local time is always UTC |
| `gmtime` | C89 | ✅ Complete | |
| `asctime` | C89 | ✅ Complete | Returns `NULL` if a field is out of range |
| `ctime` | C89 | ⚠️ Partial | Local time is always UTC |
| `localtime_r` † | POSIX.1-1996 | ⚠️ Partial | Local time is always UTC. In C since C23 |
| `gmtime_r` † | POSIX.1-1996 | ✅ Complete | In C since C23 |
| `asctime_r` † | POSIX.1-1996 | ✅ Complete | Returns `NULL` if a field is out of range. Removed in POSIX.1-2024 |
| `ctime_r` † | POSIX.1-1996 | ⚠️ Partial | Local time is always UTC. Removed in POSIX.1-2024 |
| `strftime` | C89 | ✅ Complete | Supports all C99 conversions. The time zone is always UTC |
| `difftime` | C89 | ✅ Complete | |

### `<uchar.h>`

The multibyte encoding is UTF-8. `char8_t`, `char16_t` and `char32_t` hold UTF-8, UTF-16 and UTF-32 code units.

| Function | Standard | Status | Note |
|---|---|---|---|
| `mbrtoc8` | C23 | ✅ Complete | |
| `c8rtomb` | C23 | ✅ Complete | |
| `mbrtoc16` | C11 | ✅ Complete | |
| `c16rtomb` | C11 | ✅ Complete | |
| `mbrtoc32` | C11 | ✅ Complete | |
| `c32rtomb` | C11 | ✅ Complete | |

### `<wchar.h>`

The multibyte encoding is UTF-8 and a `wchar_t` holds a UTF-32 code point. The data of a wide oriented stream is UTF-8.

| Function | Standard | Status | Note |
|---|---|---|---|
| `btowc` | C95 | ✅ Complete | |
| `wctob` | C95 | ✅ Complete | |
| `mbsinit` | C95 | ✅ Complete | |
| `mbrlen` | C95 | ✅ Complete | |
| `mbrtowc` | C95 | ✅ Complete | |
| `wcrtomb` | C95 | ✅ Complete | |
| `mbsrtowcs` | C95 | ✅ Complete | |
| `wcsrtombs` | C95 | ✅ Complete | |
| `wcslen` | C95 | ✅ Complete | |
| `wcscpy` | C95 | ✅ Complete | |
| `wcsncpy` | C95 | ✅ Complete | |
| `wcscat` | C95 | ✅ Complete | |
| `wcsncat` | C95 | ✅ Complete | |
| `wcscmp` | C95 | ✅ Complete | |
| `wcsncmp` | C95 | ✅ Complete | |
| `wcscoll` | C95 | ✅ Complete | Same as `wcscmp` in the `"C"` locale |
| `wcsxfrm` | C95 | ✅ Complete | |
| `wcschr` | C95 | ✅ Complete | |
| `wcsrchr` | C95 | ✅ Complete | |
| `wcsspn` | C95 | ✅ Complete | |
| `wcscspn` | C95 | ✅ Complete | |
| `wcspbrk` | C95 | ✅ Complete | |
| `wcsstr` | C95 | ✅ Complete | |
| `wcstok` | C95 | ✅ Complete | |
| `wmemchr` | C95 | ✅ Complete | |
| `wmemcmp` | C95 | ✅ Complete | |
| `wmemcpy` | C95 | ✅ Complete | |
| `wmemmove` | C95 | ✅ Complete | |
| `wmemset` | C95 | ✅ Complete | |
| `wcstod` | C95 | ✅ Complete | |
| `wcstof` | C99 | ✅ Complete | |
| `wcstold` | C99 | ✅ Complete | `long double` has the same format as `double` |
| `wcstol` | C95 | ✅ Complete | See `strtol` |
| `wcstoll` | C99 | ✅ Complete | See `strtol` |
| `wcstoul` | C95 | ✅ Complete | See `strtol` |
| `wcstoull` | C99 | ✅ Complete | See `strtol` |
| `wcsftime` | C95 | ✅ Complete | See `strftime` |
| `fgetwc` | C95 | ✅ Complete | |
| `getwc` | C95 | ✅ Complete | |
| `getwchar` | C95 | ✅ Complete | |
| `fgetws` | C95 | ✅ Complete | |
| `fputwc` | C95 | ✅ Complete | |
| `putwc` | C95 | ✅ Complete | |
| `putwchar` | C95 | ✅ Complete | |
| `fputws` | C95 | ✅ Complete | |
| `ungetwc` | C95 | ✅ Complete | One wide character of push back is guaranteed |
| `fwide` | C95 | ✅ Complete | |
| `fwprintf` | C95 | ✅ Complete | See `printf` |
| `wprintf` | C95 | ✅ Complete | See `printf` |
| `swprintf` | C95 | ✅ Complete | See `printf` |
| `vfwprintf` | C95 | ✅ Complete | See `printf` |
| `vwprintf` | C95 | ✅ Complete | See `printf` |
| `vswprintf` | C95 | ✅ Complete | See `printf` |
| `fwscanf` | C95 | ✅ Complete | See `scanf` |
| `wscanf` | C95 | ✅ Complete | See `scanf` |
| `swscanf` | C95 | ✅ Complete | See `scanf` |
| `vfwscanf` | C99 | ✅ Complete | See `scanf` |
| `vwscanf` | C99 | ✅ Complete | See `scanf` |
| `vswscanf` | C99 | ✅ Complete | See `scanf` |

### `<wctype.h>`

The functions classify and map ASCII characters only, which is permitted by the C standard. All other code points belong to no class and map to themselves.

| Function | Standard | Status | Note |
|---|---|---|---|
| `iswalnum` | C95 | ✅ Complete | |
| `iswalpha` | C95 | ✅ Complete | |
| `iswblank` | C99 | ✅ Complete | |
| `iswcntrl` | C95 | ✅ Complete | |
| `iswdigit` | C95 | ✅ Complete | |
| `iswgraph` | C95 | ✅ Complete | |
| `iswlower` | C95 | ✅ Complete | |
| `iswprint` | C95 | ✅ Complete | |
| `iswpunct` | C95 | ✅ Complete | |
| `iswspace` | C95 | ✅ Complete | |
| `iswupper` | C95 | ✅ Complete | |
| `iswxdigit` | C95 | ✅ Complete | |
| `wctype` | C95 | ✅ Complete | |
| `iswctype` | C95 | ✅ Complete | |
| `towlower` | C95 | ✅ Complete | |
| `towupper` | C95 | ✅ Complete | |
| `wctrans` | C95 | ✅ Complete | |
| `towctrans` | C95 | ✅ Complete | |

## Extension Headers

The extension headers live in the `ext` directory. A header that has the same name as a standard C header includes that header, except for `<ext/math.h>`.

### `<ext/atomic.h>`

A small subset of the C11 `<stdatomic.h>` header plus typed functions for the `atomic_int` type.

| Function | Standard | Status | Note |
|---|---|---|---|
| `atomic_flag_test_and_set` | C11 | ✅ Complete | |
| `atomic_flag_clear` | C11 | ✅ Complete | |
| `atomic_init` | C11 | ⚠️ Partial | Macro. Only supports `atomic_int` |
| `atomic_int_store` | Serena | ✅ Complete | |
| `atomic_int_load` | Serena | ✅ Complete | |
| `atomic_int_exchange` | Serena | ✅ Complete | |
| `atomic_int_compare_exchange_strong` | Serena | ✅ Complete | |
| `atomic_int_fetch_add` | Serena | ✅ Complete | |
| `atomic_int_fetch_sub` | Serena | ✅ Complete | |
| `atomic_int_fetch_or` | Serena | ✅ Complete | |
| `atomic_int_fetch_xor` | Serena | ✅ Complete | |
| `atomic_int_fetch_and` | Serena | ✅ Complete | |

### `<ext/bit.h>`

Similar to parts of the C23 `<stdbit.h>` header, but with different names.

| Function | Standard | Status | Note |
|---|---|---|---|
| `leading_zeros_uc` | Serena | ✅ Complete | |
| `leading_zeros_us` | Serena | ✅ Complete | |
| `leading_zeros_ui` | Serena | ✅ Complete | Macro |
| `leading_zeros_ul` | Serena | ✅ Complete | |
| `leading_zeros_ull` | Serena | ✅ Complete | |
| `leading_ones_uc` | Serena | ✅ Complete | |
| `leading_ones_us` | Serena | ✅ Complete | |
| `leading_ones_ui` | Serena | ✅ Complete | Macro |
| `leading_ones_ul` | Serena | ✅ Complete | |
| `leading_ones_ull` | Serena | ✅ Complete | |
| `ispow2_ui` | Serena | ✅ Complete | Macro |
| `ispow2_ul` | Serena | ✅ Complete | |
| `ispow2_ull` | Serena | ✅ Complete | |
| `ispow2_sz` | Serena | ✅ Complete | Macro |
| `pow2_ceil_ui` | Serena | ✅ Complete | Macro |
| `pow2_ceil_ul` | Serena | ✅ Complete | Returns 0 if the result does not fit into the type |
| `pow2_ceil_ull` | Serena | ✅ Complete | See `pow2_ceil_ul` |
| `pow2_ceil_sz` | Serena | ✅ Complete | Macro |
| `log2_ceil_ui` | Serena | ✅ Complete | Macro |
| `log2_ceil_ul` | Serena | ✅ Complete | Returns 0 for the values 0 and 1 |
| `log2_ceil_ull` | Serena | ✅ Complete | See `log2_ceil_ul` |
| `log2_ceil_sz` | Serena | ✅ Complete | Macro |

### `<ext/byteswap.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `bswap_16` | Serena | ✅ Complete | Also found in glibc |
| `bswap_32` | Serena | ✅ Complete | Also found in glibc |
| `bswap_64` | Serena | ✅ Complete | Also found in glibc |

### `<ext/ckdint.h>`

Typed versions of the C23 [`<stdckdint.h>`](#stdckdinth) macros.

| Function | Standard | Status | Note |
|---|---|---|---|
| `ckd_int_add` | Serena | ✅ Complete | |
| `ckd_int_sub` | Serena | ✅ Complete | |
| `ckd_int_mul` | Serena | ✅ Complete | |
| `ckd_uint_add` | Serena | ✅ Complete | |
| `ckd_uint_sub` | Serena | ✅ Complete | |
| `ckd_uint_mul` | Serena | ✅ Complete | |
| `ckd_long_add` | Serena | ✅ Complete | |
| `ckd_long_sub` | Serena | ✅ Complete | |
| `ckd_long_mul` | Serena | ✅ Complete | |
| `ckd_ulong_add` | Serena | ✅ Complete | |
| `ckd_ulong_sub` | Serena | ✅ Complete | |
| `ckd_ulong_mul` | Serena | ✅ Complete | |
| `ckd_llong_add` | Serena | ✅ Complete | |
| `ckd_llong_sub` | Serena | ✅ Complete | |
| `ckd_llong_mul` | Serena | ✅ Complete | |
| `ckd_ullong_add` | Serena | ✅ Complete | |
| `ckd_ullong_sub` | Serena | ✅ Complete | |
| `ckd_ullong_mul` | Serena | ✅ Complete | |

### `<ext/endian.h>`

POSIX declares these functions in `<endian.h>`. All of them are macros. Also includes `<ext/byteswap.h>`.

| Function | Standard | Status | Note |
|---|---|---|---|
| `htobe16` | POSIX.1-2024 | ✅ Complete | |
| `htobe32` | POSIX.1-2024 | ✅ Complete | |
| `htobe64` | POSIX.1-2024 | ✅ Complete | |
| `be16toh` | POSIX.1-2024 | ✅ Complete | |
| `be32toh` | POSIX.1-2024 | ✅ Complete | |
| `be64toh` | POSIX.1-2024 | ✅ Complete | |
| `htole16` | POSIX.1-2024 | ✅ Complete | |
| `htole32` | POSIX.1-2024 | ✅ Complete | |
| `htole64` | POSIX.1-2024 | ✅ Complete | |
| `le16toh` | POSIX.1-2024 | ✅ Complete | |
| `le32toh` | POSIX.1-2024 | ✅ Complete | |
| `le64toh` | POSIX.1-2024 | ✅ Complete | |

### `<ext/hash.h>`

Functions to compute hash values from strings, byte arrays and scalar values.

| Function | Standard | Status | Note |
|---|---|---|---|
| `hash_scalar` | Serena | ✅ Complete | Macro. Same as `hash_djb2_scalar` |
| `hash_ptr` | Serena | ✅ Complete | Macro. Same as `hash_djb2_ptr` |
| `hash_string` | Serena | ✅ Complete | Macro. Same as `hash_djb2_string` |
| `hash_bytes` | Serena | ✅ Complete | Macro. Same as `hash_djb2_bytes` |
| `hash_djb2_scalar` | Serena | ✅ Complete | Macro |
| `hash_djb2_ptr` | Serena | ✅ Complete | Macro |
| `hash_djb2_string` | Serena | ✅ Complete | |
| `hash_djb2_bytes` | Serena | ✅ Complete | |

### `<ext/inttypes.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `uimaxdiv` | Serena | ✅ Complete | Unsigned version of `imaxdiv` |

### `<ext/math.h>`

All functions are macros that may evaluate their arguments more than once.

| Function | Standard | Status | Note |
|---|---|---|---|
| `__abs` | Serena | ✅ Complete | |
| `__min` | Serena | ✅ Complete | |
| `__max` | Serena | ✅ Complete | |
| `__clamp` | Serena | ✅ Complete | |
| `__Ceil_PowerOf2` | Serena | ✅ Complete | Rounds up to a multiple of a power of 2 |
| `__Floor_PowerOf2` | Serena | ✅ Complete | Rounds down to a multiple of a power of 2 |
| `__Ceil_Ptr_PowerOf2` | Serena | ✅ Complete | Pointer version of `__Ceil_PowerOf2` |
| `__Floor_Ptr_PowerOf2` | Serena | ✅ Complete | Pointer version of `__Floor_PowerOf2` |

### `<ext/nanotime.h>`

Functions to work with high-resolution time and duration values. These functions saturate instead of overflowing or underflowing.

| Function | Standard | Status | Note |
|---|---|---|---|
| `nanotime_from` | Serena | ✅ Complete | Macro |
| `nanotime_from_sec` | Serena | ✅ Complete | Macro |
| `nanotime_from_ms` | Serena | ✅ Complete | Negative values give `NANOTIME_ZERO` |
| `nanotime_from_us` | Serena | ✅ Complete | Negative values give `NANOTIME_ZERO` |
| `nanotime_ms` | Serena | ✅ Complete | Saturates to `LONG_MAX` |
| `nanotime_us` | Serena | ✅ Complete | Saturates to `LONG_MAX` |
| `nanotime_ns` | Serena | ✅ Complete | |
| `nanotime_isset` | Serena | ✅ Complete | Macro |
| `nanotime_isvalid` | Serena | ✅ Complete | Macro |
| `nanotime_set` | Serena | ✅ Complete | Macro |
| `nanotime_clear` | Serena | ✅ Complete | Macro |
| `nanotime_eq` | Serena | ✅ Complete | Macro |
| `nanotime_lt` | Serena | ✅ Complete | Macro |
| `nanotime_le` | Serena | ✅ Complete | Macro |
| `nanotime_gt` | Serena | ✅ Complete | Macro |
| `nanotime_ge` | Serena | ✅ Complete | Macro |
| `nanotime_add` | Serena | ✅ Complete | Saturates to `NANOTIME_INF` |
| `nanotime_sub` | Serena | ✅ Complete | Saturates to `NANOTIME_ZERO` |
| `nanotime_normalize` | Serena | ✅ Complete | |

### `<ext/queue.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `queue_add_first` | Serena | ✅ Complete | |
| `queue_add_last` | Serena | ✅ Complete | |
| `queue_insert` | Serena | ✅ Complete | |
| `queue_remove_first` | Serena | ✅ Complete | |
| `queue_remove` | Serena | ✅ Complete | |
| `_queue_add_first` | Serena | ✅ Complete | Macro version of `queue_add_first` |
| `_queue_add_last` | Serena | ✅ Complete | Macro version of `queue_add_last` |
| `_queue_remove_first` | Serena | ✅ Complete | Macro version of `queue_remove_first`. Does not return the node |
| `queue_empty` | Serena | ✅ Complete | Macro |
| `queue_node_as` | Serena | ✅ Complete | Macro |
| `queue_for_each` | Serena | ✅ Complete | Macro |
| `deque_add_first` | Serena | ✅ Complete | |
| `deque_add_last` | Serena | ✅ Complete | |
| `deque_insert` | Serena | ✅ Complete | |
| `deque_remove` | Serena | ✅ Complete | |
| `deque_remove_first` | Serena | ✅ Complete | |
| `deque_remove_last` | Serena | ✅ Complete | |
| `deque_empty` | Serena | ✅ Complete | Macro |
| `deque_node_as` | Serena | ✅ Complete | Macro |
| `deque_for_each` | Serena | ✅ Complete | Macro |
| `deque_for_each_reversed` | Serena | ✅ Complete | Macro |

### `<ext/rc.h>`

A collection of efficient and atomic reference counting functions.

| Function | Standard | Status | Note |
|---|---|---|---|
| `rc_retain` | Serena | ✅ Complete | |
| `rc_release` | Serena | ✅ Complete | |
| `rc_getcount` | Serena | ✅ Complete | For debugging only |

### `<ext/stdio.h>`

Integer only versions of printf and scanf functions do not depend on the internal libc floating point support package. Using them in an application in place of the regular printf and scanf functions will yield a smaller executable.

| Function | Standard | Status | Note |
|---|---|---|---|
| `fdreopen` | Serena | ✅ Complete | Like `freopen`, but for a file descriptor |
| `fopen_callbacks` | Serena | ✅ Complete | |
| `fopen_memory` | Serena | ✅ Complete | |
| `filemem` | Serena | ✅ Complete | |
| `tmpnam_r` | Serena | ✅ Complete | Also found in glibc |
| `iprintf` | Serena | ✅ Complete | Integer only version of `printf` |
| `viprintf` | Serena | ✅ Complete | Integer only version of `vprintf` |
| `fiprintf` | Serena | ✅ Complete | Integer only version of `fprintf` |
| `vfiprintf` | Serena | ✅ Complete | Integer only version of `vfprintf` |
| `siprintf` | Serena | ✅ Complete | Integer only version of `sprintf` |
| `vsiprintf` | Serena | ✅ Complete | Integer only version of `vsprintf` |
| `sniprintf` | Serena | ✅ Complete | Integer only version of `snprintf` |
| `vsniprintf` | Serena | ✅ Complete | Integer only version of `vsnprintf` |
| `asiprintf` | Serena | ✅ Complete | Integer only version of `asprintf` |
| `vasiprintf` | Serena | ✅ Complete | Integer only version of `vasprintf` |
| `iscanf` | Serena | ✅ Complete | Integer only version of `scanf` |
| `viscanf` | Serena | ✅ Complete | Integer only version of `vscanf` |
| `fiscanf` | Serena | ✅ Complete | Integer only version of `fscanf` |
| `vfiscanf` | Serena | ✅ Complete | Integer only version of `vfscanf` |
| `siscanf` | Serena | ✅ Complete | Integer only version of `sscanf` |
| `vsiscanf` | Serena | ✅ Complete | Integer only version of `vsscanf` |

### `<ext/stdlib.h>`

| Function | Standard | Status | Note |
|---|---|---|---|
| `itoa` | Serena | ✅ Complete | The radix must be 2, 8, 10 or 16 |
| `ltoa` | Serena | ✅ Complete | See `itoa` |
| `lltoa` | Serena | ✅ Complete | See `itoa` |
| `utoa` | Serena | ✅ Complete | See `itoa` |
| `ultoa` | Serena | ✅ Complete | See `itoa` |
| `ulltoa` | Serena | ✅ Complete | See `itoa` |

### `<ext/string.h>`

These functions return a pointer to the terminating NUL character of the destination string, which makes it easy to chain calls.

| Function | Standard | Status | Note |
|---|---|---|---|
| `strcpy_x` | Serena | ✅ Complete | Same as the POSIX.1-2008 function `stpcpy` |
| `strcat_x` | Serena | ✅ Complete | |
| `strncpy_x` | Serena | ✅ Complete | Always writes exactly one NUL character. The destination must have room for `n` + 1 characters |
| `strncat_x` | Serena | ✅ Complete | |

## Headers without Functions

These headers only define types, constants and other macros.

| Header | Standard | Status | Note |
|---|---|---|---|
| `<errno.h>` | C89 | ✅ Complete | Every virtual processor has its own `errno`. Defines a subset of the POSIX error codes and additional Serena error codes |
| `<iso646.h>` | C95 | ✅ Complete | |
| `<limits.h>` | C89 | ✅ Complete | Also defines the C23 width macros |
| `<stdbool.h>` | C99 | ⚠️ Partial | vbcc does not implement `_Bool`, so `bool` is an `unsigned char`. Assigning a value keeps only its low 8 bits. Compare the value with `!= 0` before you assign it |
| `<stdint.h>` | C99 | ✅ Complete | Includes the integer constant macros (e.g. `INT64_C`). Also defines the C23 width macros |
| `<stdnoreturn.h>` | C11 | ✅ Complete | |
| `<ext/errno.h>` | Serena | ✅ Complete | Adds the `errno_t` type |
| `<ext/limits.h>` | Serena | ✅ Complete | Adds the limits of `off_t` and `ssize_t` |

## Missing Headers

Libc does not provide the following C standard headers:

| Header | Standard | Alternative |
|---|---|---|
| `<stdatomic.h>` | C11 | [`<ext/atomic.h>`](#extatomich) |
| `<stdbit.h>` | C23 | [`<ext/bit.h>`](#extbith) |
| `<threads.h>` | C11 | [Dispatch queues](https://github.com/dplanitzer/Serena/wiki/Dispatch-Queues), [virtual processors](https://github.com/dplanitzer/Serena/wiki/Virtual-Processors-(vcpus)), `<serena/mtx.h>` and `<serena/cnd.h>` |
