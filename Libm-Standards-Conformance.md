# Libm Standards Conformance

This page lists the functions that Serena's math library libm provides, the standard that each one comes from and its implementation status. Functions are grouped by the header in which they are declared. Function-like macros are listed too. See [Libc Standards Conformance](https://github.com/dplanitzer/Serena/wiki/Libc-Standards-Conformance) for the C library.

Libm implements the C99 math library for real numbers. It is based on OpenLibm. Complex numbers are not supported because the vbcc compiler does not implement them.

Most functions exist in a `double`, a `float` and a `long double` version. These versions share a table row and are listed in this order. The C standard introduced the `float` (`f` suffix) and `long double` (`l` suffix) versions of the C89 functions in C99.

**Standard** names the standard that introduced the function. *Extension* marks functions that are not part of any standard. They are also found in the BSD or GNU math libraries. Functions marked with † are only declared if `_POSIX_SOURCE` is defined.

| Status | Meaning |
|---|---|
| ✅ Complete | Implemented and conforms to the listed standard |
| ⚠️ Partial | Implemented, but with a limitation that is described in the note |
| ❌ Missing | Not implemented |

## Header Index

[`<complex.h>`](#complexh),
[`<fenv.h>`](#fenvh),
[`<float.h>`](#floath),
[`<math.h>`](#mathh),
[`<tgmath.h>`](#tgmathh)

## General Limitations

* `long double` has the same format as `double`. The `long double` functions call the `double` functions.
* The vbcc compiler folds expressions like `x - x`, `x / x` and `x / 0.0` to a constant at compile time. The library uses such expressions to generate NaNs and infinities and to raise floating-point exceptions. That's why a number of functions return 0 or 1 instead of a NaN or an infinity if an argument is invalid. They do not raise the invalid or divide-by-zero exception in this case either. These functions are marked as partial and the note lists the affected arguments. Check the arguments before you call such a function instead of checking the result. The functions return the expected results for all other arguments.
* Errors are reported through floating-point exceptions only. The functions do not set `errno`, which means that `math_errhandling` is `MATH_ERREXCEPT`.

## `<complex.h>`

The header exists, but it does not declare anything if it is compiled with vbcc.

| Function | Standard | Status | Note |
|---|---|---|---|
| `cacos`, `cacosf`, `cacosl` | C99 | ❌ Missing | |
| `casin`, `casinf`, `casinl` | C99 | ❌ Missing | |
| `catan`, `catanf`, `catanl` | C99 | ❌ Missing | |
| `ccos`, `ccosf`, `ccosl` | C99 | ❌ Missing | |
| `csin`, `csinf`, `csinl` | C99 | ❌ Missing | |
| `ctan`, `ctanf`, `ctanl` | C99 | ❌ Missing | |
| `cacosh`, `cacoshf`, `cacoshl` | C99 | ❌ Missing | |
| `casinh`, `casinhf`, `casinhl` | C99 | ❌ Missing | |
| `catanh`, `catanhf`, `catanhl` | C99 | ❌ Missing | |
| `ccosh`, `ccoshf`, `ccoshl` | C99 | ❌ Missing | |
| `csinh`, `csinhf`, `csinhl` | C99 | ❌ Missing | |
| `ctanh`, `ctanhf`, `ctanhl` | C99 | ❌ Missing | |
| `cexp`, `cexpf`, `cexpl` | C99 | ❌ Missing | |
| `clog`, `clogf`, `clogl` | C99 | ❌ Missing | |
| `cabs`, `cabsf`, `cabsl` | C99 | ❌ Missing | |
| `cpow`, `cpowf`, `cpowl` | C99 | ❌ Missing | |
| `csqrt`, `csqrtf`, `csqrtl` | C99 | ❌ Missing | |
| `carg`, `cargf`, `cargl` | C99 | ❌ Missing | |
| `cimag`, `cimagf`, `cimagl` | C99 | ❌ Missing | |
| `conj`, `conjf`, `conjl` | C99 | ❌ Missing | |
| `cproj`, `cprojf`, `cprojl` | C99 | ❌ Missing | |
| `creal`, `crealf`, `creall` | C99 | ❌ Missing | |
| `CMPLX`, `CMPLXF`, `CMPLXL` | C11 | ❌ Missing | Macros |

## `<fenv.h>`

These functions access the floating-point environment of the FPU.

| Function | Standard | Status | Note |
|---|---|---|---|
| `feclearexcept` | C99 | ✅ Complete | |
| `fegetexceptflag` | C99 | ✅ Complete | |
| `feraiseexcept` | C99 | ✅ Complete | Raising `FE_OVERFLOW` or `FE_UNDERFLOW` also raises `FE_INEXACT`. An exception whose trap is enabled traps |
| `fesetexceptflag` | C99 | ✅ Complete | |
| `fetestexcept` | C99 | ✅ Complete | |
| `fegetround` | C99 | ✅ Complete | |
| `fesetround` | C99 | ✅ Complete | |
| `fegetenv` | C99 | ✅ Complete | |
| `feholdexcept` | C99 | ✅ Complete | |
| `fesetenv` | C99 | ✅ Complete | |
| `feupdateenv` | C99 | ✅ Complete | |
| `fesetexcept` | C23 | ✅ Complete | |
| `fetestexceptflag` | C23 | ✅ Complete | |
| `fegetmode` | C23 | ✅ Complete | |
| `fesetmode` | C23 | ✅ Complete | |
| `feenableexcept` † | Extension | ✅ Complete | Returns the previously enabled exceptions |
| `fedisableexcept` † | Extension | ✅ Complete | Returns the previously enabled exceptions |

## `<float.h>`

This header only defines constants.

| Header | Standard | Status | Note |
|---|---|---|---|
| `<float.h>` | C89 | ⚠️ Partial | `FLT_ROUNDS` is always 1 and does not reflect a change of the rounding mode by `fesetround`. The macros that were added in C11 (e.g. `FLT_TRUE_MIN` and `FLT_DECIMAL_DIG`) are not defined |

`FLT_EVAL_METHOD` is 2 because the FPU evaluates expressions with extended precision.

## `<math.h>`

### Classification and Comparison

These are macros that accept any floating-point type. They may evaluate their arguments more than once.

| Function | Standard | Status | Note |
|---|---|---|---|
| `fpclassify` | C99 | ✅ Complete | |
| `isfinite` | C99 | ✅ Complete | |
| `isinf` | C99 | ✅ Complete | |
| `isnan` | C99 | ✅ Complete | |
| `isnormal` | C99 | ✅ Complete | |
| `signbit` | C99 | ✅ Complete | |
| `isgreater` | C99 | ✅ Complete | |
| `isgreaterequal` | C99 | ✅ Complete | |
| `isless` | C99 | ✅ Complete | |
| `islessequal` | C99 | ✅ Complete | |
| `islessgreater` | C99 | ✅ Complete | |
| `isunordered` | C99 | ✅ Complete | |

### Trigonometric Functions

| Function | Standard | Status | Note |
|---|---|---|---|
| `acos`, `acosf`, `acosl` | C89 | ⚠️ Partial | Returns 0 instead of a NaN if \|x\| > 1 or x is a NaN |
| `asin`, `asinf`, `asinl` | C89 | ⚠️ Partial | Returns 0 instead of a NaN if \|x\| > 1 or x is a NaN |
| `atan`, `atanf`, `atanl` | C89 | ✅ Complete | |
| `atan2`, `atan2f`, `atan2l` | C89 | ✅ Complete | |
| `cos`, `cosf`, `cosl` | C89 | ⚠️ Partial | Returns 0 instead of a NaN if x is infinite or a NaN |
| `sin`, `sinf`, `sinl` | C89 | ⚠️ Partial | Returns 0 instead of a NaN if x is infinite or a NaN |
| `tan`, `tanf`, `tanl` | C89 | ⚠️ Partial | Returns 0 instead of a NaN if x is infinite or a NaN |

### Hyperbolic Functions

| Function | Standard | Status | Note |
|---|---|---|---|
| `acosh`, `acoshl` | C99 | ⚠️ Partial | Returns 0 instead of a NaN if x < 1 |
| `acoshf` | C99 | ✅ Complete | |
| `asinh`, `asinhf`, `asinhl` | C99 | ✅ Complete | |
| `atanh`, `atanhf`, `atanhl` | C99 | ⚠️ Partial | Returns 0 instead of an infinity if \|x\| = 1 and 0 instead of a NaN if \|x\| > 1 or x is a NaN |
| `cosh`, `coshf`, `coshl` | C89 | ✅ Complete | |
| `sinh`, `sinhf`, `sinhl` | C89 | ✅ Complete | |
| `tanh`, `tanhf`, `tanhl` | C89 | ✅ Complete | |

### Exponential and Logarithmic Functions

| Function | Standard | Status | Note |
|---|---|---|---|
| `exp`, `expf`, `expl` | C89 | ✅ Complete | |
| `exp2`, `exp2f`, `exp2l` | C99 | ✅ Complete | |
| `expm1`, `expm1f`, `expm1l` | C99 | ✅ Complete | |
| `frexp`, `frexpf`, `frexpl` | C89 | ✅ Complete | |
| `ilogb`, `ilogbf`, `ilogbl` | C99 | ✅ Complete | |
| `ldexp`, `ldexpf`, `ldexpl` | C89 | ✅ Complete | |
| `log`, `logf`, `logl` | C89 | ⚠️ Partial | Returns 0 instead of a negative infinity if x is 0 and 0 instead of a NaN if x < 0 |
| `log10`, `log10f`, `log10l` | C89 | ⚠️ Partial | See `log` |
| `log1p`, `log1pf`, `log1pl` | C99 | ⚠️ Partial | Returns 0 instead of a negative infinity if x is -1 and 0 instead of a NaN if x < -1 |
| `log2`, `log2f`, `log2l` | C99 | ⚠️ Partial | See `log` |
| `logb`, `logbf`, `logbl` | C99 | ✅ Complete | |
| `modf`, `modff`, `modfl` | C89 | ✅ Complete | |
| `scalbn`, `scalbnf`, `scalbnl` | C99 | ✅ Complete | |
| `scalbln`, `scalblnf`, `scalblnl` | C99 | ✅ Complete | |

### Power and Absolute Value Functions

| Function | Standard | Status | Note |
|---|---|---|---|
| `cbrt`, `cbrtf`, `cbrtl` | C99 | ✅ Complete | |
| `fabs`, `fabsf`, `fabsl` | C89 | ✅ Complete | |
| `hypot`, `hypotf`, `hypotl` | C99 | ✅ Complete | |
| `pow`, `powf`, `powl` | C89 | ⚠️ Partial | Returns 0 instead of a NaN if x is negative and finite and y is finite and not an integer |
| `sqrt`, `sqrtf`, `sqrtl` | C89 | ✅ Complete | |

### Error and Gamma Functions

| Function | Standard | Status | Note |
|---|---|---|---|
| `erf`, `erff`, `erfl` | C99 | ✅ Complete | |
| `erfc`, `erfcf`, `erfcl` | C99 | ✅ Complete | |
| `lgamma`, `lgammaf`, `lgammal` | C99 | ⚠️ Partial | Returns 0 instead of an infinity if x is 0 or a negative integer. The POSIX variable `signgam` is not provided, use `lgamma_r` instead |
| `tgamma`, `tgammaf`, `tgammal` | C99 | ⚠️ Partial | Returns 0 instead of an infinity if the result is too big (x > 171.63) and 0 instead of a NaN if x is a negative integer, negative infinity or a NaN |

### Rounding and Remainder Functions

| Function | Standard | Status | Note |
|---|---|---|---|
| `ceil`, `ceilf`, `ceill` | C89 | ✅ Complete | |
| `floor`, `floorf`, `floorl` | C89 | ✅ Complete | |
| `nearbyint`, `nearbyintf`, `nearbyintl` | C99 | ✅ Complete | |
| `rint`, `rintf`, `rintl` | C99 | ✅ Complete | |
| `lrint`, `lrintf`, `lrintl` | C99 | ✅ Complete | |
| `llrint`, `llrintf`, `llrintl` | C99 | ✅ Complete | |
| `round`, `roundf`, `roundl` | C99 | ✅ Complete | |
| `lround`, `lroundf`, `lroundl` | C99 | ✅ Complete | |
| `llround`, `llroundf`, `llroundl` | C99 | ✅ Complete | |
| `trunc`, `truncf`, `truncl` | C99 | ✅ Complete | |
| `fmod`, `fmodf`, `fmodl` | C89 | ⚠️ Partial | Returns 1 instead of a NaN if x is infinite, y is 0 or one of the arguments is a NaN |
| `remainder`, `remainderf`, `remainderl` | C99 | ⚠️ Partial | See `fmod` |
| `remquo`, `remquof`, `remquol` | C99 | ⚠️ Partial | See `fmod` |

### Manipulation, Maximum, Minimum and Other Functions

| Function | Standard | Status | Note |
|---|---|---|---|
| `copysign`, `copysignf`, `copysignl` | C99 | ✅ Complete | |
| `nan`, `nanf`, `nanl` | C99 | ✅ Complete | |
| `nextafter`, `nextafterf`, `nextafterl` | C99 | ✅ Complete | |
| `nexttoward`, `nexttowardf`, `nexttowardl` | C99 | ✅ Complete | |
| `fdim`, `fdimf`, `fdiml` | C99 | ✅ Complete | |
| `fmax`, `fmaxf`, `fmaxl` | C99 | ✅ Complete | |
| `fmin`, `fminf`, `fminl` | C99 | ✅ Complete | |
| `fma`, `fmaf`, `fmal` | C99 | ✅ Complete | Implemented in software |

### POSIX Functions and Extensions

The header also defines the POSIX constants (e.g. `M_PI`) if `_POSIX_SOURCE` is defined.

| Function | Standard | Status | Note |
|---|---|---|---|
| `j0`, `j1`, `jn` † | POSIX.1-2001 | ✅ Complete | |
| `y0`, `y1`, `yn` † | POSIX.1-2001 | ⚠️ Partial | Returns 0 instead of a negative infinity if x is 0 and 0 instead of a NaN if x < 0 |
| `j0f`, `j1f`, `jnf` † | Extension | ✅ Complete | |
| `y0f`, `y1f`, `ynf` † | Extension | ⚠️ Partial | See `y0` |
| `lgamma_r`, `lgammaf_r`, `lgammal_r` † | Extension | ⚠️ Partial | Returns 0 instead of an infinity if x is 0 or a negative integer |
| `sincos`, `sincosf`, `sincosl` † | Extension | ⚠️ Partial | Stores 0 instead of a NaN if x is infinite or a NaN |
| `isinff` † | Extension | ✅ Complete | |
| `isnanf` † | Extension | ✅ Complete | |
| `dremf` † | Extension | ⚠️ Partial | BSD name of `remainderf`. See `fmod` |
| `isopenlibm` | Extension | ✅ Complete | Specific to OpenLibm. Always returns 1 |

### Missing C23 Functions

None of the functions and macros that C23 added to `<math.h>` are implemented. The `f` and `l` versions are not listed.

| Functions | Status | Description |
|---|---|---|
| `acospi`, `asinpi`, `atanpi`, `atan2pi`, `cospi`, `sinpi`, `tanpi` | ❌ Missing | Trigonometric functions in units of pi |
| `exp10`, `exp10m1`, `exp2m1`, `log10p1`, `log2p1`, `logp1`, `llogb` | ❌ Missing | Exponential and logarithmic functions |
| `compoundn`, `pown`, `powr`, `rootn`, `rsqrt` | ❌ Missing | Power functions |
| `roundeven`, `fromfp`, `ufromfp`, `fromfpx`, `ufromfpx` | ❌ Missing | Rounding functions |
| `nextup`, `nextdown`, `canonicalize` | ❌ Missing | Manipulation functions |
| `fmaximum`, `fmaximum_mag`, `fmaximum_num`, `fmaximum_mag_num`, `fminimum`, `fminimum_mag`, `fminimum_num`, `fminimum_mag_num` | ❌ Missing | Maximum and minimum functions |
| `fadd`, `fsub`, `fmul`, `fdiv`, `fsqrt`, `ffma` | ❌ Missing | Functions that round the result to a narrower type |
| `iscanonical`, `iseqsig`, `issignaling`, `issubnormal`, `iszero` | ❌ Missing | Classification and comparison macros |

## `<tgmath.h>`

The type-generic macros call the `float` or `double` version of a `<math.h>` function based on the type of the arguments. They evaluate every argument once. The status below covers the macros themselves. The limitations of the functions that they call apply too.

| Function | Standard | Status | Note |
|---|---|---|---|
| `acos`, `asin`, `atan`, `acosh`, `asinh`, `atanh`, `cos`, `sin`, `tan`, `cosh`, `sinh`, `tanh`, `exp`, `log`, `pow`, `sqrt`, `fabs` | C99 | ⚠️ Partial | Complex arguments are not supported |
| `atan2`, `cbrt`, `ceil`, `copysign`, `erf`, `erfc`, `exp2`, `expm1`, `fdim`, `floor`, `fma`, `fmax`, `fmin`, `fmod`, `frexp`, `hypot`, `ilogb`, `ldexp`, `lgamma`, `llrint`, `llround`, `log10`, `log1p`, `log2`, `logb`, `lrint`, `lround`, `nearbyint`, `nextafter`, `nexttoward`, `remainder`, `remquo`, `rint`, `round`, `scalbln`, `scalbn`, `tgamma`, `trunc` | C99 | ✅ Complete | |
| `carg`, `cimag`, `conj`, `cproj`, `creal` | C99 | ❌ Missing | Need complex numbers |
