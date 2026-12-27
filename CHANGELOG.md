# Bait Changelog
All notable changes are documented in this file.

> Bait is currently in an Alpha State (`0.0.x`). Breaking changes may occur at any time.


## 0.0.11 - unreleased
### Compiler internals
- ast: Store all nodes in one flat pool per compilation and refer to children by id (`ExprId`, `StmtId`)

### Standard Library
- builtin:
  - _[C]_ `f32.str()` and `f64.str()` print the shortest round-tripping decimal, formatted like in JS


## 0.0.10 - 2026-11-28
### Standard Library
- builtin:
  - _[C]_ string methods
    - Add `split()`, `split_lines()`, `trim_space()`, `is_upper()`, `is_capital()`, `toI32()`, `toF64()`
    - Out-of-range index reads return `0` like in JS
    - Fix infinite loop of `index()` and `replace()` on multi-char patterns
  - _[C]_ []string method: `join()`
  - _[C]_ map methods: `contains()`, `values()`, `clear()`
  - _[C]_ array methods: `delete()`, `insert()`, `concat()`, `reverse()`, `reverse_in_place()`, `filter()`
  - _[C]_ Check array bounds and panic on `last()` of empty arrays
  - _[C]_ Fix array capacity growth
  - Fix `all_after()` and `all_after_last()` for multi-char patterns
- os:
  - _[C]_ functions: `read_lines()`, `getenv()`, `setenv()`, `tmp_dir()`, `abs_path()`, `arch()`, `chdir()`, `cp()`, `executable()`, `file_mod_time()`, `getwd()`, `home_dir()`, `input()`, `is_root()`, `mkdir()`, `mkdir_all()`, `resource_abs_path()`, `rm()`, `rmdir()`, `rmdir_all()`, `symlink()`, `user_os()`
  - _[C]_ `platform()` detects the actual OS instead of always returning `linux`
  - _[C]_ Fix `ls()` and `exec()` accessing freed string
  - _[C]_ `exec()` captures stderr separately and returns the actual exit code
  - _[C]_ `system()` returns the exit code instead of the raw wait status
  - _[C]_ Fix `write_file()` with `%` characters
  - _[C]_ `read_file()` and `read_bytes()` read binary files, return null-terminated strings and panic if the file cannot be read
  - `ls()` returns sorted results, so the order is filesystem independent
  - _[JS]_ Fix `file_mod_time()` crashing on fractional milliseconds
- math:
  - add function `pow()`
  - _[C]_ functions: `ceil()`, `log2()`
- strconv: new package with `atoi()` and `atof()`
- time: _[C]_ implement the package
- strings: `Builder`
  - `str()` clears the builder after returning its string
  - _[C]_ `str()` returns null-terminated strings
  - Add methods `at()`, `substr()` and `truncate()`
  - _[JS]_ Store UTF-16 code units to preserve non-ASCII text
  - _[JS]_ Fix stack overflow when converting large builders

### C Backend
- Implement sum types: tagged union with boxed variants, smartcasts, `is`, `as`, `str()` and equality
- Implement result type, `!`, `or {}` and error handling
- Implement auto-string conversion for enums
- Prefix enum values with their enum name to avoid clashes with other enums and C identifiers
- Support explicit enum values
- Generate equality functions for structs and aliases
- Implement hashmaps
- Implement floats
- Arrays
  - Implement comparison
  - Implement auto-string conversion
  - Fix `slice()` to copy its data
  - Fix element type of inferred empty arrays
- Fix integer overflows
- Fix loop labels
- Fix type definitions that use types declared later (e.g. aliases of structs)
- Implement function types as C function pointers in struct fields and parameters
- Increase test coverage
- Fix empty struct field inits with tcc
- Fix zero values of empty struct fields with tcc
- Fix struct fields named like C keywords (e.g. `default`, `signed`) on access and in `str()`
- Initialize struct fields with their default values
- Fix default values of sum type struct fields
- Implement generic structs: one C struct per instance, e.g. `Foo[i32]`
- Fix `@noreturn` calls in branches of `if` and `match` expressions
- Fix top-level array, map and call constants with tcc
- Fix `static` variables with non-constant initialisers
- Fix `if` and `match` expressions in top-level constants
- Fix non-test `assert`, which never fired for comparisons
- Fix `str()` of pointers
- Fix rebinding pointer variables
- Fix `static` variables inside anonymous functions
- Fix default values of by-value struct fields
- Fix zero values of array and map struct fields
- Reading a missing map key inserts the default value, like in JS
- Pass `mut` parameters by reference and make `for mut` values point to the element
- Maps have reference semantics like in JS; copied structs get copies of their maps
- Fix sum type `as` casts on `!` calls and panic on casts with a mismatching variant
- Fix order of generated equality functions for nested arrays; compare pointers by address
- Allocate `&Struct{}` on the heap
- Fix pointer/value conversions in arguments, returns and array pushes
- Generate `str()` functions for maps, aliases and results
- Fix empty char literals and `\$` escapes in strings
- C interop: use `struct foo` for C structs, allow lowercase C struct inits (`#C.pollfd{}`) and writing `mut` fields of C structs from any package
- The compiler can compile itself with the C backend

### JS Backend
- Fix wrapping of `i8`, `i16` and `i32`
- Number comparisons return `bool` instead of numbers
- Fix octal escapes in interpolated strings
- Truncate narrowing integer casts
- Use `0n` as default value of `i64` and `u64`
- Emit `i64` and `u64` literals as BigInt
- Structs have value semantics: they are copied on assignment, in struct, array and map inits, when pushed and when returned. Arrays and maps inside a copied struct are copied too
- Fix references to numbers, strings, pointers and other non-object values (`&n`, `*ptr`)
- Fix empty char literals
- Ignore `#C.` code instead of generating it
- Pass `mut` parameters by reference and make `for mut` values refer to the element, also for numbers, strings and reassigned structs

### Performance
- gen: Improve Performance by optimizing reserved keyword lookup (~5x for self compile)
- Store arrays in hot lookup paths as constants
- token: Utilize enum ranges for token kind lookups instead of array scans
- _[JS]_ Only create the default value of map reads if the key is missing
- parser: Only create token positions when they are stored
- checker: Reuse the result of failed scope and attribute lookups
- ast: Store type symbols by reference, so lookups do not copy them
- _[JS]_ Clone structs with a constructor that keeps the hidden class instead of `Object.assign`
- _[JS]_ Use shared classes for references to array elements and struct fields

### CLI and Tooling
- check-md: add `--backend` option
- add tool `fast` to measure compiler self-compilation time across commits
- rename `gen-baitjs` to `gen-bootstrap`: the `bait-lang/bootstrap` repo (formerly `baitjs`) now contains `bait.js` and `bait.c`
- make: bootstrap from `~/.bait/bootstrap`
- tools and test runners support running a natively compiled compiler
- Default output name of `foo.c.bt` / `foo.js.bt` drops the backend suffix (`foo` / `foo.js`)

### Testing
- respect `.c.bt` and `.js.bt` file extensions for test files
- in/out tests run on the C backend
- CI: run all `tests` and `lib` tests on the C backend

### Compiler internals
- parser: support `pub type` and error instead of hanging on invalid `pub` statements
- parser: parse struct inits of all-uppercase names like `A{}`
- transformer: move struct field defaults that need statements (`or {}`, `if`) into functions
- gen: use `strings.Builder` instead of string concatenation
- escape: fix `char()` mangling non-ASCII text
- lexer: show the actual character in `unexpected char` errors
- parser: scope generic params to their function or struct, so they no longer clash with types of the same name
- checker: an `as` cast inside an expression no longer smartcasts the variable
- checker: report the original alias in alias cycles

### Other Changes
- CI: add linux-tcc job
- gen: do not generate main call in script mode
- gen: Handle more expressions in failed asserts
- checker: fix number promotion in function call arguments
- checker: error for functions with `mut` parameters used as values and for `mut` parameters of anonymous functions, as function types cannot express them yet
- Generics:
  - fix stale concrete types on shared generic call nodes
  - resolve concrete types of nested generic calls in the correct order
- remove `test-all` tool


## 0.0.9 - 2026-04-17
### Breaking Changes
- Syntax: Require argument names in function type declarations ([GH-308](https://github.com/bait-lang/bait/pull/308))
- Dependencies: Bait now uses Bun instead of NodeJS to run JS output

### New Language Features
- Array slicing using range indexing: `arr[low..high]`
- Properly implement integer auto-promotion for compatible types

### Checker Improvements
- Warn if return value of function is unused
- IndexExpr: Check index type
- Check for import alias name conflicts
- Properly warn if FFI is used in a file intended for a different backend
- Improve various error messages and reduce noise
- Functions can no longer be shadowed by variables
- Check mutability of for-in-expr
- Infer type of last expr in or-block
- Do not infer invalid number type for indexing
- Change `unnecessary mut` from error to warning
- Infer the type of struct field defaults from the field, e.g. for `i64` literals
- `&x` has a pointer type
- Struct init: support aliases and error for non-structs instead of crashing
- Reject anonymous functions that capture locals of the enclosing function
- Function type aliases of function types can be assigned to and called
- Variables holding a function can be called
- Error for type aliases that refer to themselves

### Standard Library
- builtin:
  - array: Add runtime bounds checking for methods `get()`, `set()` and `last()`
  - New array methods: `insert(i, el)` and `trim(new_len)`
  - array: Fix equality checking
  - move `bool.str()` to backend-agnostic code
  - _[C]_: implement `.str()` for unsigned integers

### JS Backend
- Properly escape reserved keywords in struct declarations
- Fix rare conflict between generated temporary variables
- Fix bitwise not for unsigned integers

### C Backend
- gen.c: Prevent c error if blank identifier is used
- Allow printing of more value types
- Fix u32, u64 and i64 by using correct number suffix during declaration

### Other Changes
- `static` visibility is now controlled by `pub` keyword
- lexer: Disallow floats with trailing decimal point
- parser: Fix IndexExpr and ArrayInit precedence error

### Compiler internals
- refac: improve handling of FunDecl and CallExpr
- refac(gen): move generation of test main function into transformer


## 0.0.8 - 2024-12-25
### Breaking
- Syntax: Replace field modifier groups of structs and interfaces with per-field modifiers ([GH-233](https://github.com/bait-lang/bait/pull/233))
- Syntax: Replace toplevel `global` with `static` ([GH-249](https://github.com/bait-lang/bait/issues/249))
- bait.util: Move escape related functions into `bait.util.escape`

### Error Checks
- Require initialization of struct fields containing a reference or function pointer
- Prevent calling struct fields that are not callable
- for-in: Require key and value when iterating over a map
- Prevent assigning `void` to constants and static variables
- Improve various error messages and reduce noise
- Disallow variables starting with `_`
- Prevent usage of `_` outside of assignments
- Fix repeated assign or declaration of `_`

### Result type and error handling
- Fix nested `or` blocks
- Fix handling of `break` and `continue` inside or blocks of non-void calls
- Add error if or-block return type does not match

### C Backend
- Support callable struct fields
- checker: Auto deref of method receiver
- gen: Fix escape of `'` char literal

### JS Backend
- Fix recursive struct inits
- Fix crash on `for mut x in container {}`

### CLI and Tooling
- _[C]_: Change `-o foo.c` to output the generated C code without compiling it

### Compiler internals
- Refactor scope system for clear separation of packages and FFI
- Refactor redefinition checking for toplevel symbols
- Add `transformer` to handle AST optimizations
- ast: Correctly use `name` and `pkg` fields of `Ident`

### Other Changes
- Add `LINUX` and `WINDOWS` comptime if conditions
- gen: Generate `assert` as panic outside of tests
- checker: Fix infixes in sumtpye match expr
- Change license from MPL-2.0 to MIT


## 0.0.7 - 2024-10-27
### Breaking
- Change syntax for attributes with value to `@attr('value')`
- Change operator for pointer dereferencing from `^` to `*`
- `strings.Builder`: Replace `write_chars(data []u8)` with `write_u8(c u8)`
- `os`:
  - Rename struct `Result` to `CmdRes`
  - `platform()` now returns `windows` instead of `win32` and `win64`
- `builtin`:
  - Remove `u8.is_capital()`
    - Use `u8.is_upper()` instead
  - Rename `last_index(val)` to `index_last(val)` (affects string and array)
- Remove `cli.cmdline`
  - `parse_string()` was moved into `cli`
  - `options()` was replaced by the `cli.options` package
- `bait.lexer`:
  - Rename `Lexer.get_pos()` to `Lexer.pos()`
  - Make `Lexer.val` private. Use `Lexer.val()` instead

### New Language Features
- Implement Result type (e.g. `fun foo() !<type> {}`)
- Add `or {}` block for error handling (e.g. `foo() or { println(err) }`)
- Add `!` operator for error propagation (e.g. `foo()!`)
- Support number prefixes for different bases
  - binary (e.g. `0b1001`)
  - octal (e.g. `0o123`)
  - hex (e.g. `0x12a`)
- Add bitwise operators (`~`, `&`, `|`, `^`, `<<`, `>>`)
- Implement basic conditional compilation with `$if {} $else {}`
- _[JS]_ Add `testsuite_begin()` and `testsuite_end()` functions
- _[JS]_ Implement generic structs

### Error Checks
- Fixes and improvements regarding error positions
- Disallow leading zeros in decimal numbers
- Prevent invalid number suffixes
- MatchExpr
  - Require match to be exhaustive
  - Prevent duplicate branch conditions
  - Warn if else branch is unreachable
- Prevent redefinition of types (enum, interface, struct, type alias)
- Lexer: Add unqiue error codes

### Type Checks
- Ensure function parameter type exists
- Fix existence check for array element types
- Raise error if array type cannot be inferred
- Properly check return type of `array.last()`
- Improve integer type check to infer type in e.g. array inits `[1 as u8, 2, 3]`
- Fix inferance of wrong type for if/match expr inside another if

### Generics
- checker:
  - Fix type checking for nested generic function calls
  - Fix passing generic params as arg to another generic function
- gen:
  - `typeof(G)` now prints the concrete type
  - Fix escaping of imported types in generic function calls

### JS Backend
- Improve performance of string comparison
- Fix integer over- and underflows
- Fix i64, u32 and u64 implementations by internally using BigInt

### C Backend
- Experimental generics support
- Minimal windows support (`os` package won't work)
- builder: Fixes for using the C backend on windows
- gen:
  - Implement `assert`, `break` `continue`, `enum`, `global`, anonymous functions, character literals and compile time variables
  - Auto str method generation for structs
- Fix compiling libraries
- Fix string interpolation C error with tcc
- Fix C error when calling a method on a mutable array instance

### Standard Library
- Add new package `encoding.binary`
- Add new package `hash.crc32`
- Add new package `hash.fnv1a`
- Add new package `cli.options`
- Add work in progress `math` package
- `builtin`
  - Add functions `print(msg)`, `eprint(msg)`
  - New string methods: `index_after(search, pos) i32`, `bytes() []u8`
  - Add `hex()` method for all integer types
  - New u8 methods: `is_lower()`, `is_upper()`, `is_digit()`, `is_hex_digit()`, `is_bin_digit()`
  - New `[]u8` method: `to_string()`
  - _[C]_ Implement string methods:
    - `all_before`, `all_before_last`, `all_after`, `all_after_last`
    - `index`, `last_index`, `contains`
    - `starts_with`, `ends_with`
    - `trim_left`, `trim_right`
    - `replace`, `substr`, `repeat`
  - _[C]_ Implement array method `contains`
  - _[C]_ Implement u8 method `ascii() string`
  - _[JS]_ New array method `delete()`
- `os`:
  - New function `read_bytes(path) []u8`
  - _[JS]_ New function `is_root(path) bool`
  - _[C]_ Implement functions for Linux:
    - `read_file`, `write_file`
    - `ls`, `walk_ext`
    - `file_name`, `dir`
    - `is_dir`, `join_path`, `platform`
    - `exec`, `system`

### CLI and Tooling
- `init`:
  - Add `--template` option to allow choosing a template
  - Add `bin` and `lib` templates
  - Prevent overwriting existing files
- `build`:
  - Add `-cc` option to use a custom C compiler
  - Add `-os` option to override target OS
- `self`: Use $BAITEXE as default out name
- `ast`:
  - `--tokens`: Print value of all tokens that have one
  - Print parser warnings and errors
- `doctor`: Include `cc` version

### Other Changes
- Add `$DIR` compile time variable
- Require mutable function argument if paramter is mutable
- Fix function types
- _[JS]_ Fix integer division assign that could result in a float
- gen:
  - Fix `!=` when `==` is overloaded
  - Fix if/match expr in struct init
- parser:
  - Show an info message if a file is not parsed due to package mismatch
    - Add `@silent_mismatch` attribute to suppress this message
  - Fix hangs on unexpected eof
  - Fix duplication of warnings
  - Fix typeless array inits used as call arg
- lexer:
  - Fix position of multiline strings
  - Unclosed string error now points to the opening quote
  - Prevent rare crash due to huge sequences of comments overflowing the call stack
- Many refactorings, cleanups and performance improvements
- Documentation improvements


## 0.0.6
_26 December 2023_

### Breaking
- `strings.Builder`: Rename some methods
  - `write()` to `write_chars()`
  - `write_str()` to `write()`
- Remove the tool `test-lib`
  - All standard library tests can be run with `bait test lib`
  - Compiler tests can be run with `bait test tests`
  - Tool tests can be run with `bait test cli/tools`

### Generics
- Check that concrete types for each generic type match
- Generate concrete functions on both backends
- Fix invalid error that a generic type is private
- Fix string conversion of generic types

### Package and Import System
- Import resolving order: Search for imports next to the importer first
- Significantly improve performance of import resolving
- Show builder error when
  - Imported package does not exist
  - No files belong to a imported package
  - Compiled directory is empty

### Error and Type Checks
- If conditions must be of type bool
- Prevent assigning from a void function call
- Prevent selecting fields of unsupported types (e.g. enums)
- Prevent some cases of identifier redefinition
  - Any identifier by a function name
  - Function argument by a variable
- Show an error if `break` or `continue` are not inside a loop
- Prevent invalid prefix exprs
  - `-` on non-numeric types
  - `not` on non-bool types
- Respect return type of overloaded methods
- Reduce noisy errors in the following cases
  - Assign to undefined ident
  - Method call on undefined ident
  - Use of unknown struct field in infix
  - Assign from unknown function or method

### Language Interoperability
- _[JS]_ Implement native strings `js'my str'`
- _[JS]_ Add support for declaring structs, methods, enums and type aliases
- _[JS]_ Various fixes related to interfaces

### Pointers
- Add pointer dereferencing: `^my_ptr`
- Fix `typeof()` for pointers

### CLI and Tooling
- Add `init` tool to setup new projects
- `up`: Fix make on windows
- Add option `--timings` to show time needed for all compiler stages
- `tests/output_test.bt`: Add `--fix` option
- `gen-baitjs`
  - Remove from builtin tools as it's designed for CI only
  - Various fixes related to breaking compiler changes

### Testing
- builder: Fix testing a directory with multiple test files
- `bait.util.testing`
  - BuildRunner
    - New field `oks` to check number of successful runs
    - `build_all_in_root()`: Add support for directories
    - Add new field `targets` and enum `BuildTarget` to specify what to build (default is all)
  - InOutRunner
    - Add `fix_out_file` field to overwrite out files with the actual output
    - Output tests work on windows now (internal path and line break normalization)
    - Fix checking stderr of a directory
    - Handle skips for lib tests

### Standard Library
- Add work in progress `time` package
- Add work in progress `cli` package
- Add `bait.util.timers` to aid with performance measurements
- builtin:
  - New string method `is_capital() bool`
  - New map methods `values() []any` and `clear()`
  - Implement array methods `index()` and `last_index()` on C backend too
- os:
  - Add `input(prompt) string` function _[JS]_
  - Add `exists_dir(path)` that checks if path exists and is a directory _[JS]_
  - Fix js error with `mkdir()` and `mkdir_all()` if path already exists
- strings: JS implementation of the string builder

### General Fixes
- `parser`: Fix precedence of PrefixExpr
- `checker`
  - Fix scope of smartcasted if conditions
  - Fix error for methods defined on an array of a user defined type
  - Fix error if a method shares a name with a function defined before
- `gen.js`: Fix possible crash by escaping reserved JS keywords in the `for ... in` loop

### Other Changes
- Implement real `if` and `match` expressions
- Add attribute `@noreturn`
- _[JS]_ Add support for float literals
- _[JS]_ Support struct fields of function type that are callable like methods
- Move compiler tests from `lib/bait/tests/` into `tests/`
- Complete tokenizer rewrite and rename to `lexer`
- Many refactorings, cleanups and performance enhancements
- Documentation improvements


## 0.0.5
_27 August 2023_

### Breaking
- Interfaces: Methods must not be prefixed with `fun`. Just use `method_name(...) ...`
- `bait run`: Delete executable afterwards. Use option `--keep` for old behaviour

### Windows Support
- Initial support for Windows with the JS backend, including:
  - Bootstrapping with `make.bat`
  - Symlinking
  - setup-bait GitHub Action
  - Many adjustments in lib, the compiler and tooling

### JS Backend
- Very limited and minimal generics
- Results of integer math operations are properly floored
- Support type definition for JS constants

### Standard Library
- builtin:
  - New string methods `split(delim)`, `trim_left(cutset)`, `trim_right(cutset)` _[JS backend]_
  - New array method `last()`
- `os`
  - Add `PATH_SEP` constant
  - Implement `ARGS` for C backend
  - Add function `user_args()` that returns only the arguments passed by the user
  - `dir()`: Fix trailing slashes
  - `exec()`: Fix handling of quoted arguments with whitespace
- New package `cli.cmdline` containing functions for low level command line parsing

### CLI and Tooling
- `up`, `self`: Make tools independent of working directory
- `run`:
  - Add `--keep` flag to not delete the executable after running
  - Arguments after `--` are passed to the executable
- `make.sh`: Add `--no-self` flag to compile Bait exactly one time
- `build-examples`:
  - Fix exit code on error for the C backend
  - Do not build both backends by default but respect the `--backend` option
- `self`: Respect `--out` value in success message

### Other Changes
- Check mutability of all fields in nested selector expressions
- Prevent crash with cyclic imports
- Fix executable name if compiling directories `.` or `..`
- Parser:
  - Fix crash if a fun call closing parenthesis is missing
  - Do not get stuck due to a unexpected token inside interface declaration
- C: Codegen for string interpolation
- `bait.util.testing`: Various fixes to the inout runner


## 0.0.4
_16 July 2023_

### Breaking
- Replace struct init syntax `Struct{ field: value }` with `Struct{ field = value }`

### CLI and Tooling
- Add `--library` option to build as shared library that not requires a main function
- Add `-w` and `-W` to hide warnings or turn them into errors
- `self`: Pass other options to build command
- `ast`: Add `--tokens` option to only print the tokens
- `make.sh`: Improve error robustness

### Type System
- Check types of literal map init
- Allow typeless array inits based on context

### Immutability by Default
- Implement struct field access modifiers `mut`, `pub`, `pub mut` and `global`
- Enforce immutability and privacy of struct fields
- Enforce default immutability of variables and parameters
- Support parsing of mutable method receivers, function parameters and for-in-loop variables
- Add error when assigning to a field of a immutable struct
- Error if a method that requires a mutable receiver is called on a immutable variable

### Error Checking
- Enums
  - Cannot be declared empty
  - Prevent duplicate enum variants
- Structs
  - Prevent duplicate field names
  - Sum type fields must be initialized
- Packages and Imports
  - Compiling a folder must include a file with `package main`
  - Main package must contain a main function
  - Error if a imported package contains no Bait files
  - Fix false-positive error with variable names matching an import of an import
- Many fixes and improvements regarding symbol visibility
- Prevent assigning to non-identifiers
- Fix variable redefinition error not being thrown

### Compiler
- Struct Declarations
  - Support default field values
  - Attribute support for fields and add `@required`
- Enum fields can have default values
- Add labelled `break` and `continue`
- Arrays can be preallocated with a given length
- Implement `@export: 'jsname'` that will generate `module.exports.jsname = fun`
- Fix printing type aliased values
- Parser: Fix infinite loop with statements during script mode main function
- Builder: Do not include files in a imported directory with unexpected package name

### Testing
- `bait.util.testing`
  - Add inout runner for project directories
  - Add inout runner to check stdout
  - Allow passing an array of elements to skip

### Standard Library
- `os`
  - Add `user_os()` function
  - Fix `cp()` for directories
- builtin: New `toI32()` string method
- _[C]_ Add `strings` package containing a simple string builder

### C Backend (experimental)
- Properly implement backend selection
- Limited code generation (enough for hello world and fizzbuzz)


## 0.0.3
_30 May 2023_

### Breaking
- Remove `type(var)` cast syntax in favor of `as` casting: `var as Type`
- `$FILE` comptime var now gives the relative path. Use `$ABS_FILE` for the old behaviour

### CLI and Tooling
- Add `symlink` command that will link a helper bash script which executes bait with NodeJS
- `up`: Actually print newest version after update
- `self`, `build-xxx`: Always show stderr output
- Rename `test-self` to `test-lib`
- `gen-baitjs`: Logging improvements and fix escaping bugs
- `build`: Add `--nocolor` option to disable colorized output
- Add `--verbose` option and verbose output for launching tools
- Script mode is enabled implicitly but will cause a warning

### Type System
- Infix types must match
- Match branch exprs must be of the same type as the condition
- Check types of return values
- All array init elements must be of the same type
- `as` cast: check the target type exists
- Improve type resolving of constants
- Implement enum access without specifying the name if the type is already known
- Infer struct init default value of type alias from parent type
- Fix `typeof()`
- Type check arguments of calls to special builtin array methods

### Error Checking
- Prevent redefinition of functions and methods
- Prevent shadowing of imports with variables or function parameters
- Hide noise assign errors after an error for one of the expressions was raised

### JS Interoperability
- Require JS code to be in `.js.bt` files
- Implement JS interfaces to define JS types and methods
- Imports have to follow the scheme `import 'package' as #JS.alias`
- JS functions have to be declared with their type signature

### Compiler
- Colorize error messages
- Create a system for annotating functions with attributes
  - Add `@deprecated` and `@deprecated_after`
- Implement limited method overloading using `@overload: '<operator>'`
- Fix enum type struct fields not being initialized with 0
- Fix escaping of
  - Double quotes in strings
  - Backticks in interpolated strings
  - Double quotes in char literals
- Name of the compiled file now defaults to the source name

### Testing
- `assert`
  - Fix runtime error if non-infix asserts fail
  - Fix missing assert details on fail if left side is a empty string
  - Prevent asserting exprs that do not evaluate to a bool
  - Handle more exprs in fail messages
- Add an error if a test file contains no test functions
- Add lot's of new unit tests for lib and the compiler

### Standard Library
- builtin:
  - New `string` methods:
    - `all_before()`, `all_before_last()`
    - `all_after()`, `all_after_last()`
  - New `array` methods:
    - `copy()`
    - `index()`, `last_index()`
    - `reverse()`, `reverse_in_place()`
- `os`:
  - New functions `file_mod_time()`, `rm()`, `symlink()`
  - `exec()`: Fix missing output of stderr without execution errors

### Other Changes
- Add `$ABS_FILE` compile time variable
- Improve and expand the documentation
- `make.sh`: add `--local` flag that skips pulling the last commit
- Various refactorings


## 0.0.2
_10 May 2023_

### Breaking Changes
- Remove `testing` package
- Replace `testing.assert()` with builtin `assert` keyword
- Move `bait.prefs` to `bait.preference`

### Compiler CLI and Tooling
- `build` command (it can be omitted)
- `run`, `version` and `doctor` commands
- move `help`, `self` and `up` into tools
- `build-examples`, `build-tools`, `check-md`, `test-self` and `test-all` tools
- `build`: add `--script` option to enable script mode, where no main function is required
- `self`: backup the bait.js file

### Standard Library
- new functions
  - builtin: `panic()`
  - os: `walk_ext()`, `cp()`, `chdir()`, `home_dir()`, `rmdir()`,
    `rmdir_all()`, `read_lines()`, `executable()`, `getenv()`, `setenv()`,
    `arch()`, `exec()`
- new methods: `string.split_lines()`

### Documentation
- Syntax overview as starting point for writing the docs
- GitHub: issue templates

### Other Changes
- Improve output of failed asserts (file, line, function, got and expected)
- add compile time pseudo variables
  - `$PKG`, `$FILE`, `$LINE`, `$FILE_LINE`, `$FUN`, `$BAITEXE`, `$BAITDIR`, `$BAITHASH`
- CI pipeline with some basic checks
- baitjs generation
  - move logic into `gen-baitjs` tool
  - include branch, hash and commit message from the corresponding bait commit
- Refactor preference parsing and error printing


## 0.0.1
_28 April 2023_

- Alpha Release
