# Changelog — Nyx Systems Programming Language

All notable changes to the Nyx Programming Language, compiler (`nyx.exe` / `nyxc`), standard library (`std`), and multi-dialect runtime ecosystem are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.56.1] — 2026-12-08

A corrective release. Pushing the compiler against real programs — a document
writer, a spreadsheet engine, a slide exporter, a form builder — surfaced eleven
defects that made ordinary Nyx unusable. Each is fixed at the source (emitter,
typechecker or runtime) rather than worked around. Every fix is proved by a test
that previously failed to compile.

### 🧩 C emitter — `Option[Struct]`

`Option[String]` worked but `Option[Cell]` over a `Vec[Cell]` field produced
`'rt_string_t' has no member named 'row'`. Four separate sites each independently
defaulted to a String payload:

- **`Vec.get(i)` was not typed as an Option.** Only the `Map` arm returned
  `NyxOption`, so an unannotated `let opt = self.cells.get(i)` was declared
  `int64_t`, and the body then assigned a `NyxOption` into it.
- **`unwrap()` in the inferencer returned `rt_string_t` unconditionally** while
  the emitter resolved the real element type, so the two disagreed about the same
  expression.
- **An unannotated `let opt = x.get(i)` never recorded its Option payload.**
  `OPTION_ELEM_TYPES` was only written from a type annotation.
- **`.unwrap()` on a method call had no local to consult.**
  `self.get_cell_value(..).unwrap()` is `Option[Float]`, but nothing linked the
  call to its declared return type, so `total + <string>` emitted
  `rt_string_concat` into a `double`.

### 🧩 C emitter — `Type::new(args)` vs `Type::create(args)`

Two unrelated defects made these spellings behave differently:

- **Emitter:** `is_type_name` matched `Expr::Ident` only, but `Type::new(..)`
  parses its receiver as an `Expr::Path`, so it fell through to the import-call
  path and emitted a bare `new(...)` — an implicit declaration of a function that
  does not exist, returning `void*`.
- **Typechecker:** `check_call` on a `Path` fell back to the last segment, so
  `DatabaseClient::new(..)` became bare `new`, matched the builtin
  `Vec::new`/`Map::new` arity and failed with `new: expected 0 args, got 1`. That
  error returned early and aborted codegen entirely, so the real problem surfaced
  as a wall of implicit-declaration errors with no C file written.

### 🧩 C emitter — `impl String` receiver

The signature emits `rt_string_t self` by value because the runtime takes strings
by value everywhere. Three sites disagreed: `c_type_param_str` appended `*` in the
forward declaration, `infer_c_type_from_expr` returned `{owner}*` without
consulting `VAR_TYPES`, and `VAR_TYPES` was cleared after the params were written,
discarding the correction. Result: `self->len` emitted against a by-value struct.

### 📚 Standard library

- **Duplicate `impl<T> Vec<T>` in `std/prelude.nyx`.** `std/vec.nyx` already owns
  the non-intrinsic Vec methods. A second copy could never work: inside a generic
  impl the element type `T` is unknown at the single C emission, so
  `Option.Some(self[i])` boxed a `Vec*` and the file failed with
  `unknown type name 'Vec'`. Four office modules import `std.string`, which pulls
  prelude transitively, so none of them could compile. Removed the duplicate.
- **`std/db/orm.nyx`** added, ported from the pre-0.56 tree (which uses `std::`
  imports and does not parse on 0.56.1). Query construction only; it does not
  speak the PostgreSQL wire protocol.
- **`std/office/vault.nyx`** rewritten. The previous version recorded the string
  `"Dilithium5"` and treated **Dilithium (a signature scheme), Falcon (also a
  signature scheme) and Kyber (a key-encapsulation mechanism)** as interchangeable
  values of one `algorithm` field. A signature proves authenticity; a KEM
  establishes confidentiality; neither substitutes for the other. The module now
  separates them with `KeyPurpose` and refuses a purpose that contradicts the
  algorithm family. Signing is real HMAC-SHA256, labelled as such with
  `is_public_key_signature = false`. No lattice primitive is implemented.
- **`std/office/{writer,calc,present,terminal}.nyx`** moved into `std/office/`.
  They previously existed only under `projects/`, so `import std.office.writer`
  could not resolve.
- **`std/ai/sophia_counterfactual_simulator.nyx`** moved into `std/ai/`.

### 🔗 Runtime

- **`runtime/rt_stdlib.h`** defined `static inline void assert_true(int)`, which
  collided with any user program declaring its own `assert_true(cond, label)` —
  `tests/office_test.nyx` does exactly that, and failed with
  `conflicting types for 'assert_true'`. Renamed to `rt_assert_true` /
  `rt_assert_false`, matching the `rt_` prefix every other runtime symbol uses.
- **`runtime/rt_option.h`** gained `rt_option_some_float`, and the
  `parse_int`/`parse_float` method arms no longer route to the bare
  `int64_t`/`double` runtime helpers. `std/string.nyx` declares them as returning
  `Option[Int]` / `Option[Float]`, so the raw-scalar helpers produced a
  type-mismatched assignment.

### ✅ Verification

`tests/office_test.nyx` had **never compiled** before this release. It now passes
10/10. Full suite totals:

| Suite | Assertions |
| :--- | ---: |
| `tests/office_test.nyx` | 10 |
| `vault_test.nyx` | 22 |
| `seal_test.nyx` | 18 |
| `mosca_test.nyx` | 12 |
| `seal_mosca_test.nyx` | 9 |
| `calc_test.nyx` | 32 |
| `forms_test.nyx` | 27 |
| `vecops_test.nyx` | 7 |
| `orm_test.nyx` | 4 |
| **Total** | **141** |

### 📝 Documentation corrections

The roadmap, `nyxoffice.html` and `docs/visionary-frontiers.html` described
Dilithium as *"encryption"*. It is a digital **signature** scheme. The integrity
primitive actually shipped (SHA-256 + HMAC) does resist a quantum adversary —
Shor's algorithm breaks integer factoring and discrete log, not symmetric hashes —
but it is not public-key cryptography, and the text now says so.

---

## [0.54.0] — 2026-10-26

### 🛡️ Defense-in-Depth Compiler Hardening (RISK-01 to RISK-15)
- **C23 Aliasing Hardening (RISK-13)**: Enforced `-fno-strict-aliasing` on downstream GCC/Clang invocations to eliminate Type-Based Alias Analysis (TBAA) store reordering on reused bump arena memory slots.
- **CTFE Fuel Metering & Anti-Hang Guard (RISK-08)**: Added deterministic Step Fuel budget (`MAX_STEPS = 250_000`) and recursion depth limits (`MAX_CALL_DEPTH = 128`) to `#comptime` evaluation, guaranteeing `nyx lsp` never hangs an IDE on incomplete while loops during keystroke analysis.
- **Cross-Target Pointer Truncation (RISK-14)**: Added target-aware pointer-width clipping so `#comptime` evaluating for `wasm32` / 32-bit embedded architectures truncates addresses to 32 bits instead of leaking 64-bit host assumptions.
- **DWARF Debugger Line Resynchronization (RISK-07)**: Emitted automatic `#line <end_line>` markers immediately following multi-line `#comptime` folded literals, ensuring GDB/LLDB line-step breakpoints remain 100% aligned with Nyx source code.
- **Jude Formal SMT BitVector Lowering (RISK-18)**: Upgraded Jude SMT-LIB2 emission to use 64-bit Two's Complement BitVectors (`(_ BitVec 64)`) under `QF_BVFP` instead of unbounded mathematical integers, allowing Z3/CVC5 to prove hardware integer overflow safety directly.
- **Unicode NFC Normalization & Localized Keyword Gating (RISK-10 & RISK-11)**: Normalized all incoming UTF-8 source identifiers to Unicode NFC form to prevent linking failures across macOS/Windows NFD diacritics in Yorùbá and Igbo symbols, and gated localized keyword recognition behind multi-token dialect signatures.
- **Havilah Linear Typestate Post-Dominance (RISK-04 & RISK-15)**: Added substructural containment checks ensuring consumption of linear fields (`struct.cap`) invalidates sibling borrows, and verified CFG post-dominance so early returns and `?` operators cannot bypass mandatory `conclude()`.

---

## [0.53.0] — 2026-10-16

### ⚡ Language Server Protocol (LSP Daemon)
- **Native `nyx lsp` Daemon**: Integrated JSON-RPC 2.0 language server communicating over standard I/O for editor integration (VS Code, Neovim, Helix, Zed, Emacs):
  - `textDocument/didOpen` & `textDocument/didChange`: Real-time incremental synchronization and syntax validation.
  - `textDocument/publishDiagnostics`: Instant type-checking feedback and dialect-aware diagnostic reporting.
  - `textDocument/hover`: Quick hover documentation for Nyx keywords, memory primitives (`region`, `@gen`), and types.
  - `textDocument/completion`: Context-aware keyword and snippet autocompletion.

### 🧠 Compile-Time Function Execution (`comptime`)
- **CTFE & Constant Evaluator (`comptime.rs`)**: Implemented Zig/Odin-style `#comptime` blocks and expressions.
- **Phase 5 Constant Folding**: Arithmetic, unary expressions, let-bindings, and deterministic blocks inside `comptime { ... }` evaluate at compile time and fold into pure C numeric/boolean/string literals in emitted code with zero runtime overhead.

### 📚 Built-in Documentation Generator (`nyx doc`)
- **Native Doc Generator (`docgen.rs`)**: Added `nyx doc <target> [-o <out_dir>]` compiler subcommand.
  - Automatically parses doc comments (`///`) across functions, structs, enums, traits, and African dialect declarations.
  - Generates a standalone, dark-themed HTML documentation site with real-time JavaScript search filtering and symbol indexing (`search_index.json`).
  - Documented 2,604 items across 187 standard library modules into `docs/api/`.

### 💻 1-Click Editor Extension (`.vsix`)
- **Packaged Official Extension (`nyx-lang-0.53.0.vsix`)**:
  - Full TextMate syntax highlighting grammar for standard Nyx, memory region primitives, and African language dialects (Èdè Yorùbá, Harshen Hausa, Asụsụ Igbo, Nigerian Pidgin).
  - Built-in contextual hover explanations, snippets (`comptime`, `region`, `defer`, dialect functions), and direct connection to the `nyx lsp` daemon.
  - Published for direct 1-click installation in VS Code, VSCodium, Cursor, Windsurf, and Zed.

### 📦 Sovereign Package Manager (`nyx pkg`)
- **`nyx pkg` CLI Tool**: Integrated package manager for the Nyx ecosystem:
  - `nyx pkg init [name]`: Generates a standard `nyx.pkg.json` package manifest.
  - `nyx pkg install <pkg_name>`: Automatically fetches and configures Nyx modules and language dialect libraries (such as `@nyx-yoruba`, `@nyx-hausa`, `@nyx-igbo`).
  - `nyx pkg list`: Inspects installed workspace dependencies and manifests.

### 🚀 Direct Toolchain & Code Generation
- **DWARF Source-Level Debugging**: Emitted C `#line 1 "<source>.nyx"` directives into transpiled C source prior to user item emission. In combination with `-g` DWARF symbol generation, debuggers (GDB, LLDB, and VS Code C/C++ / Native Debug) now map breakpoints, instruction pointers, and call stacks directly to `.nyx` source files.
- **`-S, --emit-asm` Native Assembly Flag**: Added compiler flag to generate clean, annotated x86-64 assembly (`.s`) directly via `gcc -S -fverbose-asm` with user-selected optimization levels.
- **`--emit-c` Transpilation Inspection**: Added direct flag to stop after phase 6 code generation, allowing developers to inspect C emitted files without triggering the host toolchain link phase.
- **`--emit-llvm` IR Generation**: Added direct flag to emit LLVM Intermediate Representation (`.ll`) via Clang.
- **`-O<level>` Optimization Control**: Supported explicit compiler optimization flags (`-O0`, `-O1`, `-O2`, `-O3`, `-Os`), defaulting to `-O2` for release builds.

### 🌐 Multilingual Localized Compiler Diagnostics
- **Native African Language Diagnostic Engine**: Upgraded `DiagnosticEngine` in `diagnostics.rs` to detect and report compilation errors, warnings, notes, and hints in the developer's selected language:
  - **Èdè Yorùbá**: Header `=== Àwọn Àkíyèsí Amúkọ̀wé Nyx ===`, severity tags `àṣìṣe`, `ìkìlọ̀`, `àkíyèsí`, `ìrànwọ́`, and translated messages (e.g. `Ayípadà tí kò tíì fìdí múlẹ̀`, `Àìbámu irúfẹ́`).
  - **Harshen Hausa**: Header `=== Binciken Mai Fassara Nyx ===`, severity tags `kuskure`, `gargadi`, `lura`, `taimako`, and translated messages (e.g. `Babu ma'anar wannan mai canzawa`, `Nau'o'in ba su dace ba`).
  - **Asụsụ Igbo**: Header `=== Nchọpụta Nchịkọta Nyx ===`, severity tags `mperi`, `ịdọ_aka_na_ntị`, `ndetu`, `enyemaka`, and translated messages (e.g. `Agbanwe akọwaghị akọwa`, `Ụdị adabaghị`).
  - **Nigerian Pidgin**: Header `=== Nyx Compiler Wahala Report ===`, severity tags `wahala`, `warning`, `notice`, `wetin-fit-help`.
  - **English (Default)**: Standard systems compiler diagnostic labels.
- **Automatic Dialect Detection**: Diagnostician inspects raw input source and automatically matches language keywords without requiring explicit `--dialect` flags.

### 📦 African Language Ecosystem Packages
- Published and distributed standalone scoped packages:
  - `@nyx-yoruba`: Èdè Yorùbá systems keyword standard dictionary and idioms.
  - `@nyx-hausa`: Harshen Hausa systems keyword standard dictionary and idioms.
  - `@nyx-igbo`: Asụsụ Igbo systems keyword standard dictionary and idioms.
  - `@nyx-i18n`: Multi-dialect synchronization and dictionary bridging engine.
- Synced standard library i18n dictionaries in `std/i18n/` covering 25 systems primitives (`region`, `enum`, `trait`, `gen`, `conclude`, `strict`).

### 🛡️ Memory Safety & Dialect Invariants
- **Path-Based Borrowing**: Integrated disjoint struct field borrowing to avoid premature promotion of short-lived allocations into parent region arenas.
- **Optional Generational Pointers (`@gen`)**: Safe dynamic cache pointer invalidation without tracing GC overhead.
- **Higher RAII for Linear Invariants (`.hav`)**: Enforces mandatory conclusion calls (`conclude`) for critical state machines (cryptographic sessions, database transactions) in the Havilah dialect.

### 🏛️ Archival & Reproducibility
- Preserved complete compiler source code for `v0.53.0` in `compiler/archive/v0.53.0/` adhering to the Historical Archival Protocol.

---

## [0.52.0] — 2026-10-12

### Added
- **Havilah Dialect Support (`.hav`)**: First-class support for linear capabilities and provable transaction conclusions.
- **Linear State Machines**: Static verification of un-dropped resources.
- **Cross-Dialect Type Resolution**: Interoperability between `.nyx`, `.zeph`, and `.hav` AST representations.

### Optimized
- Region memory arena reuse in tight loop iterations.
- Parallel module dependency resolution in `driver.rs`.

---

## [0.51.0] — 2026-10-01

### Added
- **Odin-Inspired Native Execution Context (`NyxContext`)**: Thread-local nursery allocator and thread-safe logger context embedded into generated binaries.
- **Incremental Cache Pipeline**: FNV-1a content hashing of source AST modules to eliminate redundant C transpilation.
- **Multi-File Project Compilation**: Recursive import tree discovery and automatic forward declaration collection.

---

## [0.50.3] — 2026-09-15

### Added
- **6-Phase Native Compiler Pipeline**:
  - Phase 1: Lexical analysis and Pratt parsing.
  - Phase 2: Bidirectional type checking and exhaustiveness pattern verification.
  - Phase 3: Monomorphization of generic functions and structs.
  - Phase 4: Zero-GC Region Inference and lifetime propagation.
  - Phase 5: Monadic intermediate optimizations and constant folding.
  - Phase 6: Emitted C23-compliant systems code with zero external runtime dependencies.
- Native x86-64 PE/ELF linking via host GCC/Clang toolchain.
