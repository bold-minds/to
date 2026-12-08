# to

[![tests](https://github.com/bold-minds/to/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/to/actions/workflows/test.yaml)
[![Coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/0522e19c990b7732d2ab346941bab84c/raw/coverage.json)](https://github.com/bold-minds/to/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/to.svg)](https://pkg.go.dev/github.com/bold-minds/to)
[![License: MIT](https://img.shields.io/github/license/bold-minds/to)](LICENSE)

Safe Go value conversion with fallbacks: any value to the type you need, in one call.

## Why

Values often arrive untyped or as the wrong type: environment variables are strings, JSON numbers are `float64`, config fields are `any`. Converting one safely takes several lines:

```go
port := 8080
if s := os.Getenv("PORT"); s != "" {
	if p, err := strconv.Atoi(s); err == nil {
		port = p
	}
}
```

With `to` it is one:

```go
port := to.IntOr(os.Getenv("PORT"), 8080)
```

- **Outcome-named:** `to.Int(x)`, `to.Str(x)`; no `[T]` at the call site for the common types.
- **A fallback form for each:** `IntOr`, `StrOr`, `BoolOr`, `F64Or`, `TypeOr`.
- **A generic form** (`Type[T]`) for any other target, returning a `*ConversionError` that says what failed and why.
- 14 functions, one file, no dependencies.

## Install

```bash
go get github.com/bold-minds/to
```

Requires Go 1.21 or later (see `go.mod`).

## Quick start

```go
package main

import (
	"errors"
	"fmt"
	"os"

	"github.com/bold-minds/to"
)

func main() {
	// Environment variables are strings; convert with a fallback.
	port := to.IntOr(os.Getenv("PORT"), 8080)
	debug := to.BoolOr(os.Getenv("DEBUG"), false)
	fmt.Println(port, debug)

	// Config values are often any.
	cfg := map[string]any{"timeout": 30.0, "name": "alice"}
	timeout := to.IntOr(cfg["timeout"], 60) // float64 -> int
	name := to.StrOr(cfg["name"], "unknown")
	fmt.Println(timeout, name)

	// Generic conversion with an error.
	size, err := to.Type[int64]("4096")
	fmt.Println(size, err)

	_, err = to.Type[int]("not a number")
	var ce *to.ConversionError
	if errors.As(err, &ce) {
		fmt.Println(ce.From, ce.To, ce.Reason)
	}

	// Safe pointer dereferencing.
	var namePtr *string
	fmt.Println(to.ValOr(namePtr, "anonymous"))
}
```

Output, with `PORT` and `DEBUG` unset:

```text
8080 false
30 alice
4096 <nil>
string int invalid numeric string
anonymous
```

## API

### Outcome-named conversions

```go
func Str(v any) string
func Int(v any) int
func Bool(v any) bool
func F64(v any) float64
```

Each returns the zero value on failure. `Int` and `F64` accept every numeric type, `bool` (`true` is 1), and numeric strings. `Bool` accepts every numeric type (non-zero is `true`), `bool`, and the strings `true`/`1`/`yes`/`on` and `false`/`0`/`no`/`off`. `Str` formats any value and never fails; `nil` gives `""`.

### With a fallback

```go
func StrOr(v any, fallback string) string
func IntOr(v any, fallback int) int
func BoolOr(v any, fallback bool) bool
func F64Or(v any, fallback float64) float64
```

`IntOr`, `BoolOr` and `F64Or` return `fallback` whenever conversion fails, including for `""`, so an unset environment variable gets the default.

**`StrOr` falls back only on `nil`**, because `Str` never fails on anything else: `to.StrOr("", "anonymous")` is `""`. To default an empty string, check it:

```go
name := to.Str(cfg["name"])
if name == "" {
	name = "anonymous"
}
```

### Generic conversion

```go
func Type[T any](v any) (T, error)
func TypeOr[T any](v any, fallback T) T
```

For targets without a shortcut: `int64`, `float32`, `uint8`, `time.Duration`, and named numeric types such as `type Port uint16`, with range checks against the underlying kind. `time.Duration` also accepts duration strings.

```go
timeout, err := to.Type[time.Duration]("1m30s") // 1m30s, nil
port, err := to.Type[Port]("8080")              // 8080, nil
small, err := to.Type[uint8](300)               // 0, error: value exceeds uint8 range
id := to.TypeOr[int64]("abc", -1)               // -1
```

On failure `Type` returns a `*ConversionError`.

### Pointers

```go
func Ptr[T any](v T) *T
func PtrOr[T any](v T, fallback *T) *T
func Val[T any](p *T) T
func ValOr[T any](p *T, fallback T) T
```

- `Ptr` returns a pointer to a fresh copy of `v`, never nil, even for a zero value: `to.Ptr(8080)`, `to.Ptr("")`. On Go 1.26 and later, the built-in `new(v)` does the same.
- `PtrOr` returns `fallback` when `v` is the zero value of `T` (by `reflect.Value.IsZero`), else a pointer to a copy of `v`. `to.PtrOr(formName, nil)` gives a nil `*string` for a blank form field, for JSON patch payloads with `omitempty`. A non-nil empty slice or map is not zero.
- `Val` returns `*p`, or the zero value when `p` is nil; `ValOr` returns `fallback` instead.

### `ConversionError`

```go
type ConversionError struct {
	From   string // source type, as fmt's %T prints it
	To     string // target type
	Value  any    // the original value
	Reason string // what went wrong
	Cause  error  // underlying error, if any (e.g. from strconv)
}

func (e *ConversionError) Error() string
func (e *ConversionError) Unwrap() error
```

`Unwrap` returns `Cause`, so `errors.Is` and `errors.As` see through it.

## Guarantees and limitations

- **Never panics**, on nil, wrong types, unparseable strings or nil pointers.
- **No float-to-int trap values.** NaN, ±Inf and out-of-range floats are rejected instead of becoming `math.MinInt64` (what `int(math.NaN())` gives on amd64).
- **No silent float32 overflow.** `Type[float32]` of a value above `math.MaxFloat32` is an error, not ±Inf.
- **32-bit safe.** `Type[int]` range-checks against `math.MaxInt` / `math.MinInt`, so results are the same on 386, arm and wasm.
- **Reflection only where needed:** the named-type fallback in `Type` (`time.Duration`, `type Port int64`) and `PtrOr`'s zero check. The outcome-named functions and the built-in `Type` targets use type switches.
- **No per-width shortcuts** (`Int32`, `Uint8`, ...): use `Type[T]`. **No `Must*` variants.**

### Benchmarks

`go test -bench . -benchmem -run '^$' -count 1`, Go 1.26.0, linux/amd64, Intel Core Ultra 9 275HX:

```text
BenchmarkStr_String-24                  	1000000000	         0.9442 ns/op	       0 B/op	       0 allocs/op
BenchmarkStr_Int-24                     	732042703	         1.792 ns/op	       0 B/op	       0 allocs/op
BenchmarkInt_FromString-24              	134361039	         8.557 ns/op	       0 B/op	       0 allocs/op
BenchmarkInt_FromFloat-24               	348198524	         3.535 ns/op	       0 B/op	       0 allocs/op
BenchmarkInt_FromInt-24                 	1000000000	         0.9000 ns/op	       0 B/op	       0 allocs/op
BenchmarkBool_FromString-24             	224390958	         4.965 ns/op	       0 B/op	       0 allocs/op
BenchmarkBool_FromInt-24                	467036055	         2.578 ns/op	       0 B/op	       0 allocs/op
BenchmarkF64_FromString-24              	71989990	        15.76 ns/op	       0 B/op	       0 allocs/op
BenchmarkF64_FromInt-24                 	390651981	         2.649 ns/op	       0 B/op	       0 allocs/op
BenchmarkIntOr_Success-24               	130813216	         9.322 ns/op	       0 B/op	       0 allocs/op
BenchmarkIntOr_Fallback-24              	14936338	        72.14 ns/op	     131 B/op	       3 allocs/op
BenchmarkType_Int-24                    	160355251	         7.458 ns/op	       0 B/op	       0 allocs/op
BenchmarkPtr-24                         	1000000000	         0.1341 ns/op	       0 B/op	       0 allocs/op
BenchmarkVal-24                         	1000000000	         0.1021 ns/op	       0 B/op	       0 allocs/op
BenchmarkValOr_NonNil-24                	1000000000	         0.1394 ns/op	       0 B/op	       0 allocs/op
BenchmarkValOr_Nil-24                   	1000000000	         0.1067 ns/op	       0 B/op	       0 allocs/op
BenchmarkType_NamedInt_FromString-24    	15008493	        83.06 ns/op	      24 B/op	       3 allocs/op
BenchmarkType_NamedInt_FromInt-24       	14519535	        75.30 ns/op	      24 B/op	       3 allocs/op
BenchmarkType_NamedUint_FromInt-24      	14237545	        81.52 ns/op	      12 B/op	       3 allocs/op
BenchmarkType_Duration_FromString-24    	22026536	        63.99 ns/op	       8 B/op	       1 allocs/op
BenchmarkType_Duration_FromInt64-24     	14132862	        82.17 ns/op	      24 B/op	       3 allocs/op
```

Happy paths run in 1–16 ns with zero allocations; `Ptr`, `Val` and `ValOr` are under a nanosecond. The reflect fallback for named types takes 64–83 ns with 1–3 allocations, and a failed conversion allocates its error (`IntOr_Fallback`).

## Related bold-minds packages

- [`dig`](https://github.com/bold-minds/dig): nested data navigation. Read the leaf with `dig.At`, then convert it: `raw, _ := dig.At(data, "count"); n := to.Int(raw)`.
- [`cond`](https://github.com/bold-minds/cond): a typed ternary and a blank-value check.
- [`each`](https://github.com/bold-minds/each): find, filter and group over slices.

## License

MIT. See [LICENSE](LICENSE).
